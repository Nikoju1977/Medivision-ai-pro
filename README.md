# Medivision AI Pro — base PWA PWABuilder

**Upstream-derived starter · Lit / TypeScript / Vite · No medical imaging engine**

[PWABuilder starter](https://github.com/pwa-builder/pwa-starter) · [Licence existante](LICENSE.txt) · [English overview](#english-overview)

## Architecture de la base

```mermaid
flowchart LR
 TS[TypeScript and Lit components] --> Vite[Vite build]
 Vite --> PWA[Workbox injected service worker]
 PWA --> Browser[Browser installation where supported]
```

Le [package.json](package.json) conserve le nom pwa-starter et la version 0.0.1. La [page d'accueil](src/pages/app-home.ts) présente le starter et son partage officiel. [vite.config.ts](vite.config.ts) configure VitePWA avec injectManifest. Ce n'est pas une application native Android/iOS ni une preuve de distribution sur les stores. Aucun moteur DICOM, MPR, diagnostic ou modèle IA médical n'est établi dans les sources inspectées.

## Provenance et droits

Le fichier LICENSE.txt conserve une notice Microsoft/ManifoldJS et le texte MIT ; le manifeste npm indique ISC. Ces deux indications sont conservées et leur périmètre doit être clarifié avant redistribution. Aucun droit nouveau sur le starter ou ses dépendances n'est revendiqué. Le dépôt n'est pas signalé comme fork GitHub, mais les sources portent clairement la provenance PWABuilder.

## Documentation existante

> **Statut portfolio (octobre 2026) — variante conservée, non sélectionnée dans la vitrine.** Cette base PWABuilder est conservée comme prototype de structure PWA. La référence publique pour l'imagerie et la visualisation médicale est medicalvisionproai. Aucune aptitude au diagnostic n'est revendiquée. Voir [la politique de sélection](https://github.com/Nikoju1977/Nikoju1977/blob/main/CURATION.md) et [le projet de référence](https://github.com/Nikoju1977/medicalvisionproai).


**Catégorie : prototype web / HealthTech** · Studio Niko Design

> **État actuel du dépôt :** cette branche contient essentiellement le **starter PWABuilder** (Lit, TypeScript, Vite, Workbox et Shoelace). Les fichiers `package.json` et `src/pages/app-home.ts` portent encore des identifiants et textes de démonstration du modèle initial. Il serait donc trompeur de présenter cette base comme une application médicale prête à l'emploi.

Pour le prototype documenté d'imagerie médicale de Studio Niko Design, voir le dépôt séparé **[medicalvisionproai](https://github.com/Nikoju1977/medicalvisionproai)**.

## Démarrer

Prérequis : Node.js et npm compatibles avec les dépendances du projet.

```bash
npm ci
npm run dev
```

L'URL locale est indiquée par Vite dans le terminal.

## Vérifier et construire

```bash
npm run build
```

Le script exécute TypeScript (`tsc`) puis Vite. Cette documentation ne prétend pas que la compilation, les tests ou l'installation PWA ont été validés ici.

## Structure

| Chemin | Rôle |
| --- | --- |
| `src/app-index.ts` | Composant racine Lit |
| `src/pages/app-home.ts` | Page d'accueil du starter |
| `src/components/` | Composants d'interface |
| `public/` | Ressources statiques |
| `vite.config.ts` | Configuration Vite |
| `swa-cli.config.json` | Configuration Azure Static Web Apps |

## Avant de publier une application médicale

- Remplacer le contenu de démonstration et choisir un nom de package spécifique.
- Définir le périmètre médical et les usages explicitement **exclus**.
- Vérifier les licences des composants réutilisés.
- Ajouter des tests techniques, une politique de confidentialité adaptée et une revue de sécurité.
- Ne jamais utiliser de données de patients réels dans une démonstration publique sans cadre approprié.

Ce dépôt ne revendique aucune validation clinique ni conformité réglementaire.

## Crédits

Base dérivée du [PWABuilder PWA Starter](https://github.com/pwa-builder/pwa-starter). Consulter sa documentation et les licences de ses dépendances.

[Catalogue Studio Niko Design](https://github.com/Nikoju1977).


## Qualification proposée

Vérifier le build TypeScript/Vite, les routes, le manifeste et le cache, les états hors connexion et l'installation dans les navigateurs cibles. Aucun test ni build n'a été exécuté pour cette révision.

## English overview

This repository retains an upstream-derived PWABuilder starter, with Lit, TypeScript, Vite and Workbox. It is not the separate medicalvisionproai imaging prototype. The original credits and license file are preserved; the npm ISC declaration and MIT notice require scope clarification. No imaging engine, native mobile distribution or clinical capability is claimed. No new build, device or deployment validation was performed.
