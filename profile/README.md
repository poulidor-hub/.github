# POULIDOR — parc d'applications branchées sur un Hub d'authentification self-hosted

**POULIDOR** est un petit parc d'applications métier organisé autour d'un
**Hub d'authentification auto-hébergé** : SSO par tokens JWT signés RS256, PKI
interne, registre des applications, messagerie inter-apps, sauvegardes —
l'alternative légère et maîtrisée à Keycloak/Authentik, pensée pour une
exploitation simple sur un serveur unique.

## Le parc en 7 dépôts (AGPLv3 pour le cœur, MIT pour le gabarit et le design system)

| Dépôt | Rôle | Version |
|---|---|---|
| [`HUB`](https://github.com/poulidor-hub/HUB) | Le Hub : SSO, PKI, registre des apps, messagerie, sauvegardes, WireGuard | ![v](https://img.shields.io/badge/version-3.123.3-blue) |
| [`HUBsocle`](https://github.com/poulidor-hub/HUBsocle) | Socle versionné des applications (API fine branchée sur le Hub) | ![v](https://img.shields.io/badge/version-2.46.0-blue) |
| [`HUBapp-template`](https://github.com/poulidor-hub/HUBapp-template) | Gabarit d'application branchée sur le Hub (FastAPI + React) | ![v](https://img.shields.io/badge/version-2.41.0-blue) |
| [`HUBCSS`](https://github.com/poulidor-hub/HUBCSS) | Design system CSS/JS servi aux applications | ![v](https://img.shields.io/badge/version-0.3.8-blue) |
| [`hubctl`](https://github.com/poulidor-hub/hubctl) | CLI d'administration du parc (init, update, ateliers, coffre) | ![v](https://img.shields.io/badge/version-0.28.2-blue) |
| [`hub-mcp`](https://github.com/poulidor-hub/hub-mcp) | Serveur MCP pour piloter le Hub depuis un assistant IA (~65 outils) | ![v](https://img.shields.io/badge/version-0.16.4-blue) |
| [`POULIDOR`](https://github.com/poulidor-hub/POULIDOR) | Méta-dépôt : documentation, guide interactif, scripts transverses | ![v](https://img.shields.io/badge/version-0.93.2-blue) |

## Démarrage rapide — un serveur opérationnel en ~7 min

```bash
git clone --recurse-submodules https://github.com/poulidor-hub/POULIDOR.git
cd POULIDOR
sudo ./install.sh        # installe Docker + Hub, aucune question
./hubctl doctor          # « parc sain »
```

Le Hub est alors sur `https://<IP serveur>` (credentials admin dans
`HUB_base/.env`). Guide complet : [Installer le Hub](https://github.com/poulidor-hub/POULIDOR/blob/main/docs/guide-hub/installation.html)
— et le [guide interactif du HUB](https://github.com/poulidor-hub/POULIDOR/blob/main/docs/guide-hub/index.html)
(SSO, apps, ateliers, coffre, sauvegardes).

## Une stack homogène

FastAPI · React 18 / Vite · PostgreSQL · Docker Compose — identique pour toutes
les apps. Chaque application est branchée au Hub (SSO, messagerie, sauvegardes)
et reste autonome ; `hubctl` pilote tout : installation, mise à jour, ateliers,
coffre de secrets, PRA.
