# fizzy-oidc

Authentification unique OIDC pour [Fizzy](https://github.com/basecamp/fizzy), avec provisionnement des boards par groupe à chaque connexion.

C'est une gem Rails engine qui :

- remplace les parcours magic link, inscription, authentification par passkey et fin d'inscription de Fizzy par OIDC. OIDC est la seule porte d'entrée ;
- provisionne les utilisateurs à la volée, dès leur première connexion ;
- associe les groupes de l'IdP aux boards de Fizzy par une config YAML, réconciliée à chaque connexion ;
- associe une claim « groupe admin » configurable au rôle `admin` de Fizzy ;
- laisse les admins d'un board l'ouvrir à un groupe de projet de l'IdP (« Projet X »), dont les membres viennent de la claim des groupes à la connexion.

Mono-tenant : le premier utilisateur OIDC crée le compte et devient `owner`. Tous les suivants sont ajoutés à ce même compte.

## Compatibilité

Épinglée sur le commit Fizzy `3068c2a7` (Rails 8.x, Ruby 3.4). La gem monkey-patche quatorze classes de Fizzy et surcharge six vues : attends-toi à la revoir à chaque mise à jour de Fizzy. La checklist de mise à jour est dans [`AGENTS.md`](AGENTS.md).

## Installer dans Fizzy

Dans le `Gemfile` de Fizzy :

```ruby
gem "fizzy-oidc", github: "pagbrl/fizzy-oidc"
```

Puis :

```sh
bundle install
bin/rails db:migrate
```

## Configurer

Variables d'environnement :

```
FIZZY_OIDC_ISSUER=https://id.example.com
FIZZY_OIDC_CLIENT_ID=fizzy
FIZZY_OIDC_CLIENT_SECRET=...
FIZZY_OIDC_REDIRECT_URI=https://fizzy.example.com/auth/fizzy_oidc/callback
FIZZY_OIDC_SCOPES="openid email profile groups"
FIZZY_OIDC_GROUPS_CLAIM=groups
```

Copie `config/fizzy_oidc.example.yml` vers `config/fizzy_oidc.yml` dans l'app Fizzy et modifie-le :

```yaml
account:
  name: "Acme"
mappings:
  admin_group: "fizzy-admins"
  default_boards: ["General"]
  groups:
    eng-team:
      boards: ["Backend", "Infra"]
    design:
      boards: ["Design"]
```

- `admin_group` : les utilisateurs dont la claim contient ce groupe reçoivent le rôle `admin` (le premier utilisateur est toujours `owner`).
- `default_boards` : tout utilisateur connecté reçoit l'accès à ces boards.
- `groups` : les accès aux boards par groupe. Les boards sont retrouvés par nom dans le compte. Un board manquant est journalisé et ignoré (il n'est pas créé).
- `project_group_pattern` (facultatif) : une expression régulière pour les groupes auxquels les boards peuvent être ouverts. Par défaut `\AProjet .+(?<! Admin)\z` : `Projet X`, pas son niveau admin `Projet X Admin`.

Les boards `all_access: true` sont donnés automatiquement par Fizzy à la création d'un utilisateur, et le plugin n'y touche pas. Seuls les boards listés dans le mapping sont réconciliés (ajoutés quand l'utilisateur les mérite, révoqués quand il n'a plus le groupe).

## Créer des membres avant leur première connexion

Un système extérieur (pour nous, le community manager) peut créer un membre avant qu'il se soit jamais connecté, pour le placer tout de suite sur des boards :

```
POST /:account_slug/oidc/users
Authorization: Bearer <personal access token of an admin, with write permission>
Content-Type: application/json

{"email_address": "alice@example.com", "name": "Alice"}
```

L'appel répond `201` avec le nouvel utilisateur (`id`, `name`, `role`, `active`, `email_address`), ou `200` avec l'utilisateur existant : il est idempotent. Le membre est créé vérifié, avec le rôle `member` et sans subject OIDC. À sa première connexion, l'identité est retrouvée par e-mail, liée au subject, et l'utilisateur garde tous les accès aux boards donnés entre-temps.

Pour trouver un membre par son adresse, au lieu de parcourir `GET /users` page par page :

```
GET /:account_slug/oidc/users?email=alice@example.com
Authorization: Bearer <same admin token>
```

`200` avec le membre actif (mêmes champs), `404` quand le compte n'a aucun membre actif avec cette adresse.

Pour changer l'adresse d'un membre : l'IdP a déjà prouvé la nouvelle, alors que l'API de Fizzy ne laisse un utilisateur changer que sa propre adresse, derrière un e-mail de confirmation :

```
PATCH /:account_slug/oidc/users/:user_id
Authorization: Bearer <same admin token>

{"email_address": "alice@new.example.com"}
```

`200` avec l'utilisateur, `422` si l'adresse est invalide ou déjà prise. À sa connexion suivante, il est retrouvé par son subject OIDC comme avant.

## Ce qui se passe à chaque connexion

1. Reçoit le callback OIDC sur `/auth/fizzy_oidc/callback`.
2. Cherche ou crée l'`Identity` par `(oidc_provider, oidc_subject)`, avec un repli sur l'e-mail pour la première migration des utilisateurs magic link.
3. Cherche ou amorce l'`Account`. Le tout premier utilisateur OIDC en devient l'owner.
4. Cherche ou crée le `User` de ce compte, lié à l'identité.
5. Met à jour le rôle de l'utilisateur : `owner` n'est jamais rétrogradé ; sinon `admin` s'il est dans `admin_group`, `member` dans le cas contraire.
6. Réconcilie les `Access` avec le mapping (ajout pour les groupes mérités, suppression pour les groupes révoqués, dans l'ensemble géré).
7. Fixe les groupes de projet de l'utilisateur à ceux de la claim (un `/` initial est retiré), en créant un groupe la première fois qu'il apparaît ; les accès que ces groupes donnent suivent (voir plus bas).
8. Démarre une session Fizzy et redirige dans l'app.

## Groupes de projet sur les boards

Qui peut changer l'accès d'un board peut aussi cocher des groupes de projet sur la même page, sous « Groups ». Un groupe est privé à ses membres : seuls les groupes dont tu fais partie sont proposés, jusqu'à 20 sans recherche, celui qui porte le nom du board en premier, et une recherche par nom trouve les autres, comme celle des personnes. Un groupe déjà sur le board dont tu ne fais pas partie est affiché, avec la mention « via » de ses membres, mais verrouillé : seuls ses membres peuvent le retirer, et un enregistrement le garde quoi que le formulaire envoie. L'owner et les admins du compte suivent la même règle. Cocher un groupe donne l'accès à tous ses membres ; le décocher reprend les accès que le groupe avait donnés, sauf si un autre groupe coché couvre encore la personne. Un membre qui quitte le projet les perd à sa connexion suivante.

Un accès qu'une personne avait avant qu'un groupe le lui donne est le sien : aucun groupe ne le reprend. Les accès donnés par un groupe sont enregistrés (`oidc_group_grants`), et ceux-là seuls sont révoqués. Un membre dont l'accès ne vient que d'un groupe est listé avec « via Projet X » et ne peut pas être décoché sur la page : la connexion suivante le redonnerait. Sur un board `all_access`, aucun accès n'est révoqué, comme dans Fizzy, mais l'enregistrement du groupe disparaît : dès que le groupe ne couvre plus quelqu'un sur ce board, son accès est personnel.

### Pour le community manager (API JSON)

Le JSON du board (`GET /:account_slug/boards/:id.json`) porte, à côté de `user_ids`, les membres dont l'accès ne vient que d'un groupe ; les deux sont omis sur un board `all_access` :

```json
{ "id": "…", "name": "…", "all_access": false, "user_ids": ["<user id>", "…"], "group_user_ids": ["<user id>", "…"] }
```

`PUT /:account_slug/boards/:id.json` est celui d'amont, qui exige un objet `board` (au moins `{"name": …}`). Par l'API, `user_ids` fait foi : un membre que seul un groupe fait entrer et qui en est absent perd l'accès, et l'enregistrement du groupe avec (sur la page, il reste verrouillé). Le `personal_user_ids` facultatif, au premier niveau, rend des accès personnels : chaque utilisateur listé qui a encore l'accès après l'enregistrement n'est plus celui d'un groupe, donc aucun groupe ne le reprend.

```json
{ "board": { "name": "Infra" }, "user_ids": ["<user id>", "…"], "personal_user_ids": ["<user id>", "…"] }
```

L'appartenance est la claim à la connexion : quelqu'un qui ne s'est jamais connecté n'est dans aucun groupe. Les quatre tables de la gem (`oidc_groups`, `oidc_group_memberships`, `oidc_board_groups`, `oidc_group_grants`) sont créées comme les colonnes OIDC, par `Schema.ensure!` et une migration.

## Ce que la gem monkey-patche

| Classe en amont | Méthodes | Effet |
|---|---|---|
| `SessionsController` | `new`, `create`, `destroy` | `new` affiche un bouton de connexion qui fait un POST vers `/auth/fizzy_oidc`, `create` y redirige, `destroy` déconnecte aussi de l'IdP |
| `SignupsController` | `new`, `create` | Redirigent vers la page de connexion |
| `Sessions::MagicLinksController` | `show`, `create` | Redirigent vers la page de connexion |
| `Signups::CompletionsController` | `new`, `create` | Redirigent vers la page de connexion |
| `Sessions::PasskeysController` | `create` | Redirige vers la page de connexion |
| `Cards::AssignmentsController` | `new` | Charge les assignés de la carte en une fois, pour que les coches du sélecteur ne coûtent pas une requête par membre du board |
| `User::Filtering` | `users`, `cache_key`, plus `assignee_choices`, `creator_choices`, `closer_choices`, `author_choices` | Chaque filtre de personne propose les personnes actives qui tiennent son rôle sur une carte du périmètre (« assigné à » : les assignés, « ajouté par » : les créateurs, « fermé par » : ceux qui ont fermé ; le filtre de personne d'Activity, qui filtre les événements par auteur : les auteurs des événements de la chronologie), une sous-requête SQL chacun (celle des auteurs prend environ 8 ms sur 30 000 événements, par l'index board et action) ; le périmètre est le board sur une page de board, les boards choisis dans le filtre, sinon les boards de la personne qui consulte ; les personnes déjà choisies restent listées ; la clé de cache ajoute les cartes du périmètre |
| `My::MenusController` | `show` | Les personnes du menu sont les assignés et les créateurs actifs des cartes des boards de la personne qui consulte ; l'etag ajoute ces cartes (leur nombre et le dernier `updated_at` : une nouvelle carte ou une assignation, qui touche sa carte, le change) |
| `BoardsController` | `show`, `edit`, `update` | `show` passe le board au filtre ; `edit` liste les membres plus une recherche d'au plus 20 non-membres, casse et accents ignorés, et la même chose pour les groupes de projet ; `update` lance une recherche quand un bouton Search a soumis le formulaire, et n'enregistre rien ; un enregistrement garde les membres que seul un groupe fait entrer, puis rattache les groupes cochés parmi ceux de l'utilisateur, et garde les groupes rattachés dont il ne fait pas partie |
| `Access`, `Board`, `User` | `after_destroy` | Suppriment les lignes de groupe de la gem pour ce qui a disparu ; un accès retiré n'est plus enregistré comme celui d'un groupe |
| `AvatarsHelper` | `avatar_image_tag` | `loading: "lazy"`, les options de l'appelant l'emportent |
| `Users::AvatarsController` | `show` | La redirection vers l'avatar téléversé d'un autre est mise en cache 5 minutes, en privé ; le tien reste sans cache, pour qu'une nouvelle photo s'affiche aussitôt |

Le partial d'accès au board `boards/edit/_users.html.erb` est surchargé depuis `app/views/fizzy/oidc/overrides` : il liste les membres plus une recherche, au lieu de tout le compte. `boards/show.json.jbuilder` l'est aussi : il ajoute `group_user_ids`. `dev/board_access_smoke.rb` vérifie l'aller-retour jusqu'à `#update` dans un vrai Fizzy.

La déconnexion termine la session de Fizzy, puis redirige vers l'`end_session_endpoint` de l'IdP (issu de la discovery OIDC) avec `id_token_hint` et un `post_logout_redirect_uri` qui pointe sur la page de connexion de Fizzy : enregistre `https://<fizzy-host>/*` comme URI de redirection après déconnexion valide sur le client de l'IdP. Si la discovery échoue, la déconnexion reste locale.

## Développement

### Prérequis

- Nix avec direnv : `flake.nix` apporte Ruby 3.4 (dernier patch de nixpkgs ; Fizzy épingle 3.4.8) et les bibliothèques natives ; `direnv allow` ou `nix develop` y entre.
- Ou Docker, et rien d'autre.

### Installation locale (native)

```sh
bin/setup       # bundle install
bundle exec rake test
```

### Installation locale (Docker)

Un environnement conteneurisé minimal fait tourner les tests de la gem, utile si tu n'as pas Ruby.

```sh
# With docker compose plugin:
bin/test                 # runs the test suite
bin/shell                # interactive shell in the dev image

# Without the compose plugin (e.g. plain podman):
docker build -t fizzy-oidc-dev .
docker run --rm -v "$PWD":/gem fizzy-oidc-dev
```

L'image est une Ruby 3.4.8-slim avec les outils de build et SQLite. Bundler installe dans un volume nommé, pour qu'un rebuild ne retélécharge pas les gems.

### Pile locale (Fizzy + Keycloak)

`compose.dev.yml` démarre un vrai checkout de Fizzy (épinglé sur `3068c2a7`) avec cette gem montée par `path:`, à côté d'un Keycloak où le realm `fizzy` est importé. C'est l'environnement de l'étape 3 de la checklist de mise à jour dans [`AGENTS.md`](AGENTS.md) : la suite de tests de la gem tourne contre des modèles factices et ne prouve rien sur le vrai Fizzy.

```sh
docker compose -f compose.dev.yml up --build
```

- Fizzy : http://localhost:3000
- Keycloak : http://localhost:8080 (admin / admin), realm `fizzy`
- Utilisateurs de test : `alice` (groupe `fizzy-admins`) et `bob` (groupe `eng-team`), mot de passe `password`

Fixe `KEYCLOAK_PORT` si 8080 est pris : `KEYCLOAK_PORT=18080 docker compose -f compose.dev.yml up`.

Fizzy tourne dans l'espace de noms réseau de Keycloak : `localhost:8080` désigne donc Keycloak aussi bien dans ton navigateur que dans le conteneur Fizzy. L'issuer doit s'écrire de la même façon des deux côtés, sinon la validation de l'issuer échoue. C'est le piège habituel de `localhost` contre le nom du service Docker, et c'est pourquoi les deux ports publiés dépendent du service `keycloak`.

Deux des trois obstacles à la connexion ici sont corrigés dans la gem : les colonnes OIDC sont ajoutées même quand `db:prepare` charge le schéma de Fizzy (`Schema.ensure!`), et la page de connexion est un bouton qui fait un POST vers `/auth/fizzy_oidc`, vérifié par un vrai contrôleur (`RequestValidation`) au lieu de `omniauth-rails_csrf_protection`, qui casse sur le Rails 8.2 de Fizzy. Le troisième est propre à cette pile : la discovery d'un issuer `http://` est tentée en TLS (`SWD.url_builder` vaut `URI::HTTPS` par défaut), donc un Keycloak local en `http://localhost` demande encore un contournement à la main. Un issuer `https`, comme en production, se connecte de bout en bout.

La base démarre vide (pas de seeds de Fizzy) : la première connexion OIDC amorce donc le compte et en devient l'`owner`. Les boards nommés dans `dev/fizzy_oidc.yml` ne sont pas créés pour toi, car le plugin ne crée jamais de boards : crée `General`, `Backend` et `Infra` dans l'interface, puis reconnecte-toi pour voir la réconciliation du mapping.

Où est quoi :

| Fichier | Rôle |
|---|---|
| `compose.dev.yml` | La pile. Distincte de `docker-compose.yml`, qui est l'environnement des tests unitaires de la gem : `bin/test` n'est pas touché. |
| `dev/Dockerfile.fizzy` | Clone Fizzy au pin, ajoute `gem "fizzy-oidc", path: "/gem"` à son Gemfile, lance bundle. |
| `dev/fizzy-entrypoint` | Attend Keycloak, prépare la base, démarre Puma. |
| `dev/fizzy_oidc.yml` | Le mapping groupe → board, monté sur `config/fizzy_oidc.yml`. |
| `dev/keycloak/fizzy-realm.json` | Export du realm : client `fizzy` (confidentiel, direct access grants désactivés), client scope `groups` (mapper Group Membership, chemin complet désactivé, dans l'ID token, l'access token et userinfo), groupes, utilisateurs de test. Régénère-le en configurant un Keycloak vivant puis en le ré-exportant ; un bloc `clientScopes` écrit à la main remplace les scopes intégrés de Keycloak au lieu de s'y ajouter. |

Le secret du client dans le realm et les mots de passe des utilisateurs sont des fixtures locales. Rien dans cette pile n'est joignable depuis l'extérieur de ta machine.

Le realm porte aussi un second client, `smoke`, public et avec les direct access grants activés. Il existe pour qu'un `curl` puisse obtenir un jeton sans navigateur : le client `fizzy` garde volontairement les direct access grants désactivés :

```sh
docker compose -f compose.dev.yml exec fizzy bash -c 'T=$(curl -s -d client_id=smoke -d username=alice -d password=password -d grant_type=password -d "scope=openid email profile groups" "$FIZZY_OIDC_ISSUER/protocol/openid-connect/token" | ruby -rjson -e "puts JSON.parse(STDIN.read)[\"access_token\"]"); curl -s -H "Authorization: Bearer $T" "$FIZZY_OIDC_ISSUER/protocol/openid-connect/userinfo"'
```

### Tests

Minitest, SQLite `:memory:`, modèles factices qui reprennent l'interface de Fizzy : pas besoin d'un checkout de Fizzy pour lancer la suite. Le schéma et les modèles factices sont dans `test/test_helper.rb`.

Couverture :

- `test/fizzy/oidc/claims_test.rb` : parsing du hash OmniAuth, claim des groupes configurable, validation des claims manquantes.
- `test/fizzy/oidc/config_test.rb` : chargement de l'ENV et du YAML, `group_boards` / `all_group_boards` / `admin_group` / `default_boards`.
- `test/fizzy/oidc/logout_test.rb` : URL de fin de session avec `id_token_hint`, repli sur `client_id`, déconnexion locale quand l'IdP n'a pas d'endpoint de fin de session ou que la discovery échoue.
- `test/fizzy/oidc/project_groups_test.rb` : groupes de projet : appartenances issues de la claim, proposés à leurs seuls membres, grants au rattachement, révocation au détachement et au départ, accès personnels intacts, nettoyage.
- `test/fizzy/oidc/provisioner_test.rb` : toute la matrice de réconciliation : amorçage à la première connexion, promotion et rétrogradation de rôle, protection de l'owner, grants et révocations de boards, `all_access` intact, boards inconnus ignorés, migration d'identité par repli sur l'e-mail.
- `test/fizzy/oidc/board_access_test.rb` : la page d'accès d'un board : membres listés, recherches de personnes et de groupes, groupes verrouillés, enregistrements HTML et JSON (`user_ids`, `personal_user_ids`).
- `test/fizzy/oidc/people_test.rb` : la recherche de personnes : nom ou e-mail, casse et accents ignorés, `%` et `_` littéraux, plafond de 20.
- `test/fizzy/oidc/precreator_test.rb` : création d'un membre avant sa première connexion : idempotence, e-mail vide refusé, réutilisation par la première connexion.
- `test/fizzy/oidc/schema_test.rb` : `Schema.ensure!` : colonnes sautées par un chargement de schéma, colonne du jeton d'ID, tables des groupes de projet créées une seule fois.
- `test/fizzy/oidc/user_filtering_test.rb` : les filtres de personne : qui tient quel rôle sur les cartes du périmètre, filtre d'Activity par auteur, personnes déjà choisies gardées.

## Non inclus (pour l'instant)

- **SCIM / synchronisation d'annuaire.** Le déprovisionnement n'a lieu qu'à la connexion suivante d'un utilisateur. Ceux qui ne se reconnectent plus gardent un accès périmé : fais une revue périodique, ou ajoute SCIM plus tard.
- **Création automatique de boards.** Les boards du mapping doivent déjà exister dans Fizzy. Crée-les par l'API de Fizzy (`POST /:account_slug/boards`).
- **Routage multi-tenant.** Suppose un seul `Account`.
- **Back-channel logout.** Se déconnecter d'une autre app ne termine pas la session de Fizzy.

## Contribuer

Voir [`AGENTS.md`](AGENTS.md) pour les notes d'architecture, les comportements non évidents à conserver et la checklist de déplacement du pin de Fizzy.
