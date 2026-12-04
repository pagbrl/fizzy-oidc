# AGENTS.md

Consignes pour les agents IA (et les humains) qui travaillent sur ce dépôt.

## Ce que c'est

`fizzy-oidc` est une gem Rails engine qui ajoute l'authentification unique OIDC à [Fizzy](https://github.com/basecamp/fizzy) et bloque tous les autres chemins de connexion et d'inscription. Les utilisateurs sont provisionnés à la volée depuis le callback OIDC ; les groupes de l'IdP sont associés aux boards de Fizzy par un fichier YAML.

Ce dépôt est un **plugin**, pas un fork de Fizzy. Fizzy vit en amont ; on installe cette gem dans un déploiement de Fizzy.

## Version de Fizzy épinglée

Le pin est le commit Fizzy **`3068c2a7`** (Rails 8.x, Ruby 3.4.8). Tous les monkey-patches visent cet arbre. À chaque déplacement du pin, vérifie à nouveau que chaque fichier de `lib/fizzy/oidc/patches/` a toujours son contrôleur en amont, avec les mêmes signatures d'action.

## Ce qui est monkey-patché

Tout est prepend dans `lib/fizzy/oidc/engine.rb`, dans `config.to_prepare` :

| Classe en amont | Méthodes surchargées | Effet |
|---|---|---|
| `SessionsController` | `new`, `create`, `destroy` | `new` affiche le bouton de connexion, `create` y redirige, `destroy` termine aussi la session SSO |
| `SignupsController` | `new`, `create` | Redirigent vers la page de connexion |
| `Sessions::MagicLinksController` | `show`, `create` | Redirigent vers la page de connexion |
| `Signups::CompletionsController` | `new`, `create` | Redirigent vers la page de connexion |
| `Sessions::PasskeysController` | `create` | Redirige vers la page de connexion |
| `Cards::AssignmentsController` | `new` | Charge les assignés de la carte en une fois, pour que les coches du sélecteur ne coûtent pas une requête par membre du board |
| `User::Filtering` | `users`, `cache_key`, plus `assignee_choices`, `creator_choices`, `closer_choices`, `author_choices` | Chaque filtre de personne propose les personnes actives qui tiennent son rôle sur une carte du périmètre (« assigné à » : les assignés, « ajouté par » : les créateurs, « fermé par » : ceux qui ont fermé ; le filtre de personne d'Activity, qui filtre les événements par auteur : les auteurs des événements de la chronologie), une sous-requête SQL chacun (celle des auteurs prend environ 8 ms sur 30 000 événements, par l'index board et action) ; le périmètre est le board sur une page de board, les boards choisis dans le filtre, sinon les boards de la personne qui consulte ; les personnes déjà choisies restent listées ; la clé de cache ajoute les cartes du périmètre |
| `My::MenusController` | `show` | Les personnes du menu sont les assignés et les créateurs actifs des cartes des boards de la personne qui consulte ; l'etag ajoute ces cartes (leur nombre et le dernier `updated_at` : une nouvelle carte ou une assignation, qui touche sa carte, le change) |
| `BoardsController` | `show`, `edit`, `update` | `show` passe le board au filtre ; `edit` (une réécriture, pas un `super`) liste les membres, les personnes cochées dans une recherche précédente, et une recherche par nom ou e-mail d'au plus 20 non-membres (`Fizzy::Oidc::People`, pliée en Ruby : casse et accents ignorés, `%` et `_` littéraux), puis la même chose pour les groupes de projet (`Fizzy::Oidc::ProjectGroups`), parmi les seuls groupes de l'utilisateur courant, sauf que sans requête elle propose jusqu'à 20 groupes, celui qui porte le nom du board en premier, et que les groupes rattachés dont l'utilisateur ne fait pas partie s'affichent désactivés (`locked_for`) ; `update` affiche une recherche au lieu d'enregistrer quand un bouton Search a soumis le formulaire ; un enregistrement HTML ajoute à `user_ids[]` les membres que seul un groupe fait entrer (un enregistrement JSON non : `user_ids` fait foi), puis, dans une seule transaction, appelle `super`, retire les grants de groupe des `personal_user_ids`, et rattache `ProjectGroups.kept_on` : les groupes cochés dont l'utilisateur fait partie, plus les groupes rattachés dont il ne fait pas partie (après, sinon la révision en amont révoquerait ceux qu'un nouveau groupe vient de faire entrer) |
| `Access`, `Board`, `User` | `after_destroy` (concerns inclus) | Suppriment les lignes de la gem : le grant de groupe d'un accès, les groupes rattachés et les grants d'un board (Fizzy supprime ses accès sans callbacks), les appartenances d'un utilisateur |
| `AvatarsHelper` | `avatar_image_tag` | `loading: "lazy"`, les options de l'appelant l'emportent |
| `Users::AvatarsController` | `show` | La redirection vers l'avatar téléversé d'un autre est mise en cache 5 minutes, en privé ; le tien reste sans cache, pour qu'une nouvelle photo s'affiche aussitôt |

Six vues sont surchargées : `ApplicationController.prepend_view_path` place `app/views/fizzy/oidc/overrides` en premier. `filters/settings/_assignees`, `_creators`, `_closers` et `events/index/filter/_user` sont les partials d'amont, avec `user_filtering.users` remplacé par la liste du rôle. `boards/edit/_users.html.erb` est une copie du partial d'amont. Elle affiche chaque membre comme un interrupteur coché, parce que le `#update` d'amont révoque tout membre absent de `user_ids[]`. Le champ de recherche, son bouton Search et le frame `board_access_search_results` sont dans le menu d'accès, sous `toggler__visible-when-off` : ils se masquent quand « Everyone » est activé. Le bouton Search appartient au formulaire du board (`name="search_people"`, `data-turbo-frame`) : une recherche poste donc les personnes déjà cochées, et elles reviennent cochées ; Entrée dans le champ le clique par le contrôleur `clicker` de Fizzy, et un bouton submit caché placé en premier garde Entrée un enregistrement partout ailleurs. Compare-la de nouveau au partial d'amont quand le pin bouge, puis lance `dev/board_access_smoke.rb`. `boards/show.json.jbuilder` est celui d'amont plus `group_user_ids`, que le community manager lit (contrat dans le README).

`SessionsController#destroy` termine la session de Fizzy, puis envoie le navigateur vers l'`end_session_endpoint` de l'IdP (lu dans la discovery), avec l'`id_token_hint` gardé à la connexion et un `post_logout_redirect_uri` vers la page de connexion. Si la discovery échoue, il retombe sur la déconnexion locale de Fizzy.

## Architecture

```
request  → omniauth_openid_connect middleware (mounted at /auth)
         → /auth/fizzy_oidc/callback
         → Fizzy::Oidc::CallbacksController#create
              → Claims.from_omniauth
              → Provisioner#call   (all inside ActiveRecord transaction)
                   ├── find_or_create Identity  (by provider+sub, email fallback)
                   ├── find_or_bootstrap Account  (first ever user → owner)
                   ├── find_or_create User
                   ├── reconcile_role (owner never demoted)
                   ├── reconcile_accesses (additive + revocation within managed set)
                   └── ProjectGroups.sync_member (claim's project groups → memberships → group grants)
              → start_new_session_for(identity)
              → redirect into account landing
```

Fichiers clés :

- `lib/fizzy/oidc/engine.rb` : middleware, branchement des monkey-patches et injection du chemin des migrations
- `lib/fizzy/oidc/config.rb` : configuration par ENV et YAML (Singleton avec `reload!` pour les tests)
- `lib/fizzy/oidc/claims.rb` : hash OmniAuth → claims normalisées
- `lib/fizzy/oidc/provisioner.rb` : le provisionnement d'une connexion, qui écrit dans les modèles de Fizzy ; `Precreator` et `ProjectGroups` y écrivent aussi, chacun pour son cas
- `lib/fizzy/oidc/precreator.rb` : crée un membre avant sa première connexion
- `lib/fizzy/oidc/project_groups.rb` : les groupes de projet : appartenances au login, rattachement et détachement sur un board, grants qu'ils créent ; modèles dans `app/models/fizzy/oidc/`, interrupteurs de groupe dans `app/views/fizzy/oidc/boards/`
- `lib/fizzy/oidc/logout.rb` : l'URL de fin de session de l'IdP vers laquelle le `destroy` patché redirige
- `app/controllers/fizzy/oidc/callbacks_controller.rb` : les endpoints OIDC et d'échec
- `app/controllers/fizzy/oidc/users_controller.rb` : `GET /:account_slug/oidc/users?email=` (un membre actif par adresse, 404 sinon), `POST /:account_slug/oidc/users` (le Precreator) et `PATCH /:account_slug/oidc/users/:id` (réécrit l'e-mail de l'identité), derrière l'authentification par bearer token de Fizzy et `ensure_admin`

## Comportements non évidents à conserver

- **La réconciliation des `Access` est bornée.** Seuls les boards listés dans le mapping (`default_boards` plus tout board nommé dans le `boards:` d'un groupe) peuvent être révoqués. Les accès manuels et les boards `boards.all_access = true` ne sont pas touchés. N'élargis pas ce périmètre sans vraie raison : la gem se mettrait à écraser ce que les admins ont ajouté à la main.
- **Un owner n'est jamais rétrogradé.** `reconcile_role` sort tôt sur `user.owner?`. Si tu changes cela, tu bloques les installations mono-tenant dont l'IdP ne connaît pas de groupe « owner ».
- **L'identité se cherche par `(provider, sub)` d'abord, par e-mail ensuite.** Le repli sur l'e-mail existe pour que les identités magic-link préexistantes migrent proprement à la première connexion OIDC. Ne le retire pas sans plan de migration.
- **Le premier utilisateur OIDC amorce l'Account** par `Account.create_with_owner`. Si aucun Account n'existe, il devient `owner`. C'est voulu en mono-tenant. Le multi-tenant demandera un choix de compte explicite.
- **Les colonnes OIDC ne reposent pas sur la seule migration.** Sur une base neuve, `db:prepare` charge le schéma de Fizzy et marque toutes les migrations plus anciennes comme exécutées : une fois la version du schéma de Fizzy passée au-delà de `20260412000001` (pin `3068c2a7`), une nouvelle installation ne les a jamais eues. `Schema.ensure!` s'exécute après `db:prepare`, `db:migrate` et `db:schema:load` (`engine.rb`, `rake_tasks`). Tout ce que la gem ajoute aux tables de Fizzy va là, pas dans une migration seule, `sessions.oidc_id_token` compris.
- **La page de connexion est un bouton POST, et le CSRF est vérifié par un vrai contrôleur.** OmniAuth 2 répond 404 à un GET sur `/auth/fizzy_oidc` : le `SessionsController#new` patché affiche donc `app/views/fizzy/oidc/sessions/new.html.erb`, et tous les autres patchs y redirigent. `RequestValidation` exécute le `protect_from_forgery` de `ForgeryChecksController`. Ne remets pas `omniauth-rails_csrf_protection` (la 1.0.2 appelle un `action_name` absent sur Rails 8.2, la 2.0.1 charge `ActionController::Base` au require et Fizzy ne démarre plus), et ne définis pas de contrôleur sous `lib/`, pour la même raison.
- **Chaque page élargit `form-action` à l'origine de l'issuer.** La CSP de Fizzy dit `form-action 'self'` et les navigateurs l'appliquent aux redirections qui suivent un POST de formulaire : sans cet élargissement, le POST du bouton de connexion s'arrête avant l'IdP, et celui du bouton de déconnexion du menu de chaque page aussi. `ApplicationController` le reçoit (`engine.rb`).
- **Le jeton d'ID est gardé sur la session de Fizzy** (`sessions.oidc_id_token`, posé dans le callback) pour que la déconnexion l'envoie en `id_token_hint` et saute l'écran de confirmation de l'IdP. Une session ouverte avant l'existence de la colonne n'en a pas : sa déconnexion envoie `client_id` à la place, et l'IdP demande confirmation une fois.
- **Les membres précréés sont liés par e-mail à leur première connexion.** `Precreator` fabrique une identité sans subject OIDC ; c'est le repli sur l'e-mail du Provisioner qui lui rattache le subject. Retirer ce repli abandonne tous les membres précréés.
- **Un groupe ne reprend que ce qu'il a donné.** `oidc_group_grants` enregistre les accès qu'un groupe de projet a créés ; un accès qui existait avant n'est jamais enregistré et jamais révoqué par la logique de groupe. Sur les boards `all_access`, la révocation garde l'accès, comme `Board::Accessible#revoke_from`, mais supprime quand même le grant : laissé en place, il révoquerait un accès que les admins ont gardé dès que le board redeviendrait restreint. Un membre que seul un groupe fait entrer est verrouillé sur la page d'accès et remis dans `user_ids[]` par un `update` HTML, parce que la connexion suivante lui redonnerait l'accès de toute façon. Un `update` JSON ne le fait pas : le community manager envoie les `user_ids` complets et connaît les appartenances mieux que le dernier login, et `personal_user_ids` est le moyen de transformer l'accès d'un groupe en accès personnel. Ne rattache pas de groupe à un board que le mapping YAML gère : la réconciliation de la config révoque tout accès qu'elle ne donne pas, celui du groupe compris. Elle passe en premier au login, donc le groupe redonne l'accès dans le même login, mais un membre qui quitte le groupe perd un board que le mapping lui donne aussi jusqu'à sa connexion suivante.
- **Un groupe de projet est privé à ses membres, owners et admins compris.** Seul un membre le voit proposé, peut le rattacher ou le détacher ; un groupe rattaché dont quelqu'un ne fait pas partie lui est montré désactivé. La page n'est pas la protection : `#update` intersecte les `group_ids` soumis avec les appartenances de l'utilisateur et garde tout groupe rattaché dont il ne fait pas partie (`ProjectGroups.kept_on`), donc un id forgé ne rattache rien et une case désactivée, non envoyée, ne détache rien. Filtre par sous-requêtes `where(id:)` sur `oidc_group_memberships` : la production est sur MySQL avec des ids UUID binaires, où `in_order_of(:id, …)` ne trouvait rien, et les tests unitaires sur SQLite ne le voient pas.
- **Les boards sont retrouvés par `name` dans le compte.** Un board manquant est journalisé et ignoré : le provisioner ne crée pas de boards automatiquement.

## Langue de la documentation

Toute la documentation du dépôt est en français : `README.md`, ce fichier, les autres fichiers markdown (carte DCM2-232). Les identifiants, commandes, chemins et noms de ressources restent tels quels ; les messages de commit restent en anglais conventionnel. Une doc ajoutée ou modifiée s'écrit en français.

## Lancer les tests

Les tests tournent dans un environnement Ruby en conteneur (l'hôte n'a pas forcément Ruby). SQLite `:memory:` avec des modèles factices qui reprennent l'interface de Fizzy : pas besoin d'un vrai checkout de Fizzy.

```sh
# If docker compose is available:
bin/test

# Otherwise (podman, no compose plugin):
docker build -t fizzy-oidc-dev .
docker run --rm -v "$PWD":/gem fizzy-oidc-dev
```

La suite couvre le parsing des Claims, la Config et le YAML, le Precreator, `Schema.ensure!`, l'URL de déconnexion et toute la matrice de réconciliation du Provisioner. Les modèles factices vivent dans `test/test_helper.rb` et **n'incluent pas** le callback `User::Accessor#grant_access_to_boards` de Fizzy : les tests n'affirment que les accès ajoutés par le provisioner, pas l'auto-grant de Fizzy pour les boards `all_access: true`. Garde-le en tête en écrivant de nouveaux tests.

## Ce qui n'est volontairement pas là

- **Pas de SCIM ni de synchronisation d'annuaire.** Le déprovisionnement n'a lieu qu'à la connexion suivante de l'utilisateur. Les utilisateurs obsolètes gardent leur accès indéfiniment.
- **Pas de création automatique de boards.** Les admins créent les boards à l'avance ; le plugin ne fait que donner l'accès.
- **Pas de routage multi-tenant.** `Account.first` l'emporte.
- **Pas de back-channel logout.** Se déconnecter ailleurs ne termine pas la session de Fizzy ; seule la déconnexion de Fizzy atteint l'IdP.
- **Pas d'authentification par passkey.** Les passkeys sont bloquées au niveau du contrôleur ; ne les réactive que si tu veux un second chemin d'authentification à côté d'OIDC.

## Quand Fizzy change en amont

Avant de déplacer le pin :

1. Compare ces fichiers d'amont à l'arbre épinglé :
   - `app/controllers/sessions_controller.rb`
   - `app/controllers/signups_controller.rb`
   - `app/controllers/sessions/magic_links_controller.rb`
   - `app/controllers/signups/completions_controller.rb`
   - `app/controllers/sessions/passkeys_controller.rb`
   - `app/models/identity.rb` (surtout les colonnes sur lesquelles on a ajouté des index)
   - `app/models/user.rb` et `app/models/user/role.rb` (valeurs de l'enum, sémantique d'owner)
   - `app/models/account.rb` (signature de `create_with_owner`)
   - `app/controllers/concerns/authentication.rb` (le hook `start_new_session_for`)
   - `app/controllers/boards_controller.rb` (notre `edit` est une copie, pas un `super` ; `update` doit toujours révoquer les membres absents de `user_ids[]`), et `app/views/boards/show.json.jbuilder` (copié dans `app/views/fizzy/oidc/overrides/boards/`)
   - `app/models/board/accessible.rb` (`revoke_from` ignore `all_access`, `has_many :accesses, dependent: :delete_all`), `app/models/access.rb` et `User#deactivate` (accès détruits avec leurs callbacks), sur lesquels repose le nettoyage des groupes
   - `app/views/boards/edit/_users.html.erb` (copié dans `app/views/fizzy/oidc/overrides/boards/edit/`), `app/views/boards/_access_toggle.html.erb` et `app/helpers/accesses_helper.rb` (`access_menu_tag`, `access_toggles_for`), que la copie utilise
   - `app/models/user/filtering.rb` (`users`, `cache_key`), et `app/views/filters/settings/_assignees.html.erb`, `_creators.html.erb`, `_closers.html.erb` et `app/views/events/index/filter/_user.html.erb` (copiés dans `app/views/fizzy/oidc/overrides/`) ; `app/models/user/day_timeline.rb` (`TIMELINEABLE_ACTIONS`, et les événements toujours filtrés par `creator_id`) ; `Assignment`, `Closure` et `Card` doivent toujours stocker `assignee_id`, `user_id` et `creator_id`, et les assignations doivent toujours `touch` leur carte, sinon l'etag du menu devient périmé
   - `app/controllers/my/menus_controller.rb` (notre `show` est une copie)
   - `app/controllers/cards/assignments_controller.rb`
   - `app/controllers/users/avatars_controller.rb` et `app/helpers/avatars_helper.rb`
2. Lance la suite de tests contre les modèles factices.
3. Fais un test de fumée contre un checkout de Fizzy où la gem est montée par chemin : `docker compose -f compose.dev.yml up --build` (voir la section « Pile locale » du README).
4. Obligatoire : lance l'aller-retour d'accès d'un board dans ce Fizzy, `bin/rails runner /path/to/dev/board_access_smoke.rb`. Il affiche la page d'édition d'un board, vérifie que chaque membre revient coché, fait deux recherches, enregistre, et vérifie que les membres sont gardés et que les deux personnes cherchées ont reçu l'accès ; puis il cherche et rattache un groupe de projet (l'owner est fait membre : les groupes sont privés), vérifie que son membre entre et s'affiche verrouillé, enregistre sans lui, vérifie qu'une fois l'owner sorti du groupe celui-ci s'affiche verrouillé et qu'un enregistrement le garde, et détache le groupe ; puis il lit `group_user_ids` dans le JSON du board, révoque le membre par un `user_ids` JSON, et le réclame en son nom avec `personal_user_ids` ; il crée et supprime son propre board, ses personnes et son groupe. Un membre que la surcharge n'affiche pas coché est un membre que le prochain enregistrement révoque, et aucun test unitaire ne le voit.

## Conventions

- Ruby 3.4 depuis `flake.nix` (`.envrc` → `use flake`). Fizzy épingle 3.4.8 ; le shell de dev prend le dernier patch 3.4 de nixpkgs, le Dockerfile garde 3.4.8.
- Minitest. Pas de RSpec.
- Pas de commentaires, sauf quand le POURQUOI n'est pas évident.
- La liste `add_development_dependency` du gemspec fait foi pour les dépendances de test. Le `Gemfile` se réduit à `gemspec` : n'y ajoute rien.
