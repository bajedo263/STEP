# STEP

App mobile qui aide à faire 10 000 pas par jour grâce à des trajets personnalisés, du jeu et des statistiques. Réponds en français, simplement : la personne qui pilote le projet teste sur iPhone, souvent sans ordinateur.

Les règles Expo (documentation à jour, commandes, routage, builds) sont dans AGENTS.md, à suivre aussi :

@AGENTS.md

## Technique

- React Native + Expo SDK 58, Expo Router, TypeScript strict. Écrans dans `src/app`, logique testable dans `src/lib`.
- Supabase : Auth, Postgres + PostGIS, Edge Functions. Projet `nkrkxmieqdkugtpsoufc`. Ne touche jamais à `katgzkuohmlldtbsfbon`, qui appartient à une ancienne version de l'app.
- Carte : `react-native-maps` (Apple Plans sur iPhone, Google Maps sur Android).
- Itinéraires : OpenRouteService, repli OSRM. Recherche : IGN pour les adresses, OpenRouteService pour les lieux nommés, repli Photon. Lieux à visiter : articles Wikipédia géolocalisés. Tout passe par `supabase/functions/_shared`, code partagé entre les fonctions (Deno), l'app et les tests (Node).
- Une fusion dans `main` publie l'app sur Expo (EAS Update, ouverte dans Expo Go) et déploie les Edge Functions si elles ont changé. Elle n'applique pas les migrations.

## Déjà en place

- Compte par e-mail, profil, mot de passe oublié, suppression de compte.
- Pas du jour, objectif, séries avec gels, rappels, météo (objectif allégé les jours de pluie).
- Carte : Boucle (selon l'objectif ou un nombre de pas au choix), Destination (avec détour ou directe), marche libre.
- Conquête, lieux à visiter, stats, badges, souvenirs, amis, ligues, duels, événements.
- Écrit mais jamais essayé dans une version installée : Apple Santé / Health Connect, suivi téléphone en poche, connexion Apple. La connexion Google est écrite aussi ; Apple et Google restent masquées tant que leurs variables ne sont pas dans `.env` (voir `docs/build-natif.md`).

## Décisions à respecter

- Bêta TestFlight d'abord. Premium et publicités seulement après.
- Conquête : ouverte à 10 000 pas dans la journée, quel que soit l'objectif personnel. Pas de remise à zéro quotidienne : une case expire après 7 jours, et toutes repartent de zéro à la fin de la saison (un mois civil, heure de Paris).
- Conquête sans trajet lancé : la marche libre prend aussi les cases des autres, app ouverte seulement. Rien n'est pris dans les 150 premiers mètres (pour ne pas révéler le domicile) ni au-dessus de 15 km/h.
- Pas lus dans Santé : tout compter sauf les saisies manuelles.
- Couleurs : indigo = action et ses propres cases, vert = objectif atteint, orange = lieux, rouge = rivaux, turquoise = amis. Prends-les dans `src/constants/theme.ts` plutôt qu'en dur, avec les variantes claire et sombre.
- L'app vouvoie l'utilisateur.

## Règles de travail

- Lis le code concerné avant de modifier. Une branche et une pull request par sujet ; ne fusionne pas toi-même sans accord.
- Avant chaque pull request, comme la CI :

  ```bash
  npm run lint
  npm run typecheck
  npm test
  npx expo export --platform all
  ```

- Dis clairement ce que tu n'as pas pu tester, surtout ce qui demande un vrai téléphone.
- Migrations : crée le fichier dans `supabase/migrations`, ne l'applique pas. Il est collé à la main dans l'éditeur SQL de Supabase, parfois plus tard : l'app doit fonctionner avant et après. Ne suppose pas qu'une migration du dépôt est déjà appliquée.
- Sécurité : suis `docs/securite.md`. RLS sur chaque table, aucun accès aux données privées d'un autre utilisateur, aucun secret dans le dépôt. `.env` est versionné : il ne contient que des valeurs publiques.

## Pièges connus

- **Expo Go** n'a ni Santé, ni suivi en arrière-plan, ni connexion Apple. L'app doit continuer à y marcher : teste `isExpoGo` (`src/lib/native-build.ts`) et charge ces modules à la demande, jamais par un import en tête de fichier (exemple : `src/lib/health.ts`).
- **Module natif ajouté ou modifié après un build** : augmente `version` dans `app.json` et refais un build, sinon une mise à jour EAS peut appeler du code absent de l'app installée.
- **`useSyncExternalStore`** : donne toujours un `getServerSnapshot`, sinon l'export web échoue et bloque la publication.
- **`MapView`** : jamais `pointerEvents="none"` dessus, la carte resterait figée sur iPhone. Bloque la `View` parente.
- **Edge Functions** : elles sont déployées avec `--no-verify-jwt`. Chacune doit donc vérifier elle-même la session (`auth.getUser`), comme les trois existantes.
- **Tests** : `npm test` lance Node directement sur `src/lib/*.test.ts`. Un module testé ne peut pas importer React Native ni utiliser l'alias `@/` à l'exécution : imports relatifs avec l'extension `.ts`.
- **Données du compte partagées entre écrans** : passe par `createUserResource` (`src/lib/user-resource.ts`), qui se vide au changement de compte, plutôt que de recharger dans chaque écran.
