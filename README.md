# Site vitrine de créateur de contenu

Site vitrine pensé pour s'adapter facilement à n'importe quel créateur de contenu Twitch. L'objectif est d'offrir les fonctions de base pour informer la communauté :

- statut en direct, mis à jour automatiquement ;
- dernière rediffusion et clips récents ;
- planning des diffusions ;
- liens vers les réseaux.

Démo en ligne : https://yozoravtfan.netlify.app

## Adapter le site

- **Style** : couleurs, police, tailles de texte et espacements sont des variables CSS regroupées dans `:root` (`src/styles/main.css`). Changer ces valeurs suffit à changer l'identité visuelle, sans toucher au reste du code.
- **Chaîne Twitch** : l'identifiant de la chaîne se règle dans `netlify/functions/Twitch.js` (`broadcasterLogin`) et dans les liens de `src/components/TwitchIntegration.js`.
- **Contenus** : textes, planning et réseaux sont dans `index.html`.

## Stack

| Rôle | Outil |
|---|---|
| Front | JavaScript vanilla (modules ES), CSS, Bootstrap 5 |
| Build | Vite |
| Back | Netlify Functions (Node) |
| Données | API Twitch Helix |
| Hébergement | Netlify, déploiement automatique depuis `main` |

## Architecture

```
Navigateur ──> /api/Twitch ──> Netlify Function ──> API Twitch Helix
               (redirection     (jeton OAuth
                netlify.toml)    côté serveur)
```

Le navigateur n'appelle jamais Twitch directement. Il interroge `/api/Twitch`, redirigé vers la fonction `netlify/functions/Twitch.js`. La fonction renvoie `{ isLive, stream, videos, clips, broadcaster }` :

- statut en direct ;
- dernières rediffusions ;
- clips des 30 derniers jours, ou les plus récents si la période est vide.

Le front interroge la fonction à intervalle régulier pour mettre à jour le statut sans recharger la page.

## Sécurité

- **Identifiants Twitch côté serveur uniquement** : `TWITCH_CLIENT_ID` et `TWITCH_CLIENT_SECRET` sont lus par la fonction, jamais exposés au navigateur. Le jeton OAuth (flux client credentials) est mis en cache en mémoire pour limiter les appels.
- **`.env` jamais versionné** : il est ignoré par git. `.env.example` sert de modèle.
- **CORS** : seules l'origine de production et l'origine locale sont autorisées.
- **Politique de sécurité du contenu (CSP)** dans `netlify.toml` : scripts limités au site, iframes limitées au lecteur Twitch.
- **Erreurs** : la fonction renvoie un message générique au client et garde le détail dans les logs serveur.

Un audit technique (architecture, accessibilité, cas limites) est consigné dans `AUDIT.md`.

## Lancer le projet en local

Prérequis : Node (version dans `.nvmrc`) et des identifiants d'application Twitch (type « Confidential ») créés sur https://dev.twitch.tv/console/apps.

```bash
npm install
cp .env.example .env   # puis renseigner TWITCH_CLIENT_ID et TWITCH_CLIENT_SECRET
npm run dev            # Vite + Netlify Functions sur http://localhost:8888
```

| Commande | Usage |
|---|---|
| `npm run dev` | Netlify Dev : front et fonctions, comme en production |
| `npm run dev:vite` | Front seul, sans les fonctions (pas de données Twitch) |
| `npm run build` | Build de production dans `dist/` |
| `npm run preview` | Sert le build de production en local |

## Déploiement

Netlify construit et publie automatiquement chaque push sur `main` (`npm run build`, dossier `dist/`, fonctions dans `netlify/functions/`). Les variables `TWITCH_CLIENT_ID` et `TWITCH_CLIENT_SECRET` sont définies dans les paramètres du site sur Netlify.
