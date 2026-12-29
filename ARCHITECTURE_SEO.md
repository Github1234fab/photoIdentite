# Récapitulatif Technique & SEO — Studio Photo Fabien Marceau (`photo-identite-thurins.fr`)

Ce document résume l'architecture technique, le fonctionnement des pages dynamiques et la stratégie SEO locale du site **Studio Photo Fabien Marceau** à Thurins (69510, Monts du Lyonnais), afin qu'un agent IA ou un développeur puisse comprendre immédiatement le projet et intervenir sans casser le référencement.

---

## 1. Présentation & Stack Technique

- **Domaine** : `https://photo-identite-thurins.fr`
- **Activité** : Studio photo professionnel à Thurins (69510) spécialisé dans les photos d'identité conformes OACI, e-photos numériques ANTS (permis, titre de séjour), passeports, CNI, cartes Vitale, visas, photos bébé/enfant, portraits Pro/CV, service à domicile (PMR) et séances artistiques.
- **Framework** : SvelteKit 2 (`@sveltejs/kit` 2.63) + Svelte 5 (runes `$state`, `$derived`, `$props`, `$effect`) + Vite 8.
- **Déploiement** : `@sveltejs/adapter-auto`, avec pré-génération statique (`export const prerender = true`) pour les pages SEO.
- **Commandes** : `npm run dev`, `npm run build`, `npm run check`.

---

## 2. Structure du Projet

```text
src/
├── hooks.server.js                      # Intercepte les requêtes à 2 segments et applique les redirections 301
├── params/
│   └── intentions.js                    # Param matcher SvelteKit validant les 6 slugs d'intentions autorisés
├── lib/
│   ├── data/
│   │   ├── villes.js                    # Base des 39 communes (16 prioritaires + 23 secondaires) + getRedirectTarget()
│   │   └── intentions.js                # Données marketing/SEO des intentions (seule photo-carte-identite est publiée)
│   ├── stores/
│   │   └── seoStore.svelte.js           # Store Svelte 5 réactif (city, intention) partagé entre composants
│   ├── assets/
│   │   ├── *.jpg                        # Visuels des cartes prestations
│   │   └── Capture_Photo_fabienMarceau/ # Portfolio artistique (chargé via import.meta.glob)
│   └── components/
│       ├── Hero.svelte                  # H1 dynamique, accroche, CTA téléphone, badge ultra-local
│       ├── LocalDetails.svelte          # 3 cartes 100 % locales (itinéraire, mairie DR, anti-photomaton)
│       ├── Services.svelte              # 7 cartes tarifs & prestations (dont carte Artistique avec slider + lightbox)
│       ├── LocalHub.svelte              # Maillage interne dynamique vers les 16 communes prioritaires
│       ├── About.svelte / Faq.svelte / Access.svelte / IdidemBanner.svelte
└── routes/
    ├── +layout.svelte
    ├── +page.svelte                     # Page d'accueil canonique (/)
    ├── sitemap.xml/+server.js           # Sitemap XML dynamique (accueil + 16 communes prioritaires = 17 URLs)
    └── [type_photo=intentions]/[ville]/
        ├── +page.js                     # prerender, entries(), redirections 301, calcul title/description/canonical
        └── +page.svelte                 # Template unique des 16 pages villes (<svelte:head> + composants)
static/
├── robots.txt                           # Autorise tout, pointe vers https://photo-identite-thurins.fr/sitemap.xml
├── favicon.svg                          # Source vectorielle de l'icône (caméra brune #bf9f78 sur fond #fbfbfb)
├── favicon_studio.png                   # 48x48 (généré depuis favicon.svg)
├── favicon-96.png / favicon-192.png / favicon-512.png
├── favicon.ico                          # 16 / 32 / 48 (fallback navigateurs)
├── apple-touch-icon.png                 # 180x180 (iOS, fond opaque)
└── site.webmanifest                     # Manifest PWA (icônes 192 + 512)
```

---

## 3. Stratégie SEO Locale (Architecture Consolidée)

### Principe clé : 17 pages canoniques fortes (pas de pages satellites)
Le site a été volontairement consolidé pour éviter la cannibalisation et le contenu dupliqué :
- **1 page d'accueil** : `https://photo-identite-thurins.fr/`
- **16 pages villes canoniques** au format `/photo-carte-identite/<slug-ville>` (une seule page par commune prioritaire, regroupant toutes les intentions : photo d'identité, e-photo numérique ANTS, permis de conduire, passeport, CNI, titre de séjour, carte Vitale, bébé & enfant).

### Les 16 communes prioritaires (`isPriority: true` dans `src/lib/data/villes.js`)
1. `thurins` *(studio principal)*
2. `messimy` (3 min)
3. `rontalon` (5 min)
4. `soucieu-en-jarrest` (6 min)
5. `vaugneray` (7 min)
6. `saint-laurent-dagny` (7 min)
7. `brindas` (8 min)
8. `grezieu-la-varenne` (9 min)
9. `chaponost` (10 min)
10. `craponne` (11 min)
11. `brignais` (12 min)
12. `mornant` (12 min)
13. `pollionnay` (12 min)
14. `saint-martin-en-haut` (14 min)
15. `duerne` (16 min)
16. `saint-symphorien-sur-coise` (18 min)

### Comment fonctionne la génération des pages
1. **Au build (`npm run build`)** : `entries()` dans `src/routes/[type_photo=intentions]/[ville]/+page.js` lit `villesSEO`, filtre les 16 communes avec `isPriority: true`, et pré-génère 16 fichiers HTML statiques pour `/photo-carte-identite/<ville>`.
2. **Contenu unique par ville** : chaque page injecte les données propres à sa commune depuis `villes.js` :
   - `<title>`, `<meta name="description">`, `<link rel="canonical">` (via `load()` → `<svelte:head>`)
   - `<h1>` et bandeau de proximité (`Hero.svelte`)
   - 3 cartes locales (`LocalDetails.svelte`) : temps de trajet `dist`, itinéraire `routeInfo`, mairie équipée DR `mairieRecueil`, contexte local `localContext`, et angle anti-photomaton.
3. **Maillage interne automatique** : `LocalHub.svelte` (présent sur la page d'accueil et sur toutes les pages villes) boucle dynamiquement sur `villesSEO.filter(v => v.isPriority)` et génère des liens `<a href="/photo-carte-identite/{slug}">` vers les 16 communes. Même règle dans `Footer.svelte` : les 23 communes secondaires sont rattachées à leur commune prioritaire via `nearestPriorityCityMap` et **ne doivent jamais** être liées en `/photo-carte-identite/<commune-secondaire>` (elles renvoient un 301 → ces liens gaspillaient du budget de crawl et faisaient remonter 20 anciennes URLs dans la GSC).
4. **Sitemap XML dynamique** : `src/routes/sitemap.xml/+server.js` expose automatiquement les **17 URLs canoniques** (`/` + 16 communes).

---

## 4. Routage, Filtres et Redirections 301

- **Param matcher** (`src/params/intentions.js`) : restreint `[type_photo=intentions]` aux 6 slugs historiques (`photo-identite-ants`, `photo-passeport`, `photo-carte-identite`, `photo-permis-de-conduire`, `photo-identite-bebe-enfant`, `photo-visa`). Toute autre URL à 2 segments renvoie une 404.
- **Redirections 301** (`getRedirectTarget()` dans `src/lib/data/villes.js`, appelé par `src/hooks.server.js` et `+page.js`) :
  - **200 OK** : uniquement si `ville.isPriority === true` ET `typePhoto === 'photo-carte-identite'`.
  - **301 vers `/photo-carte-identite/<ville>`** : si la ville est prioritaire mais l'intention est une ancienne intention (ex. `/photo-identite-ants/brindas` → `/photo-carte-identite/brindas`).
  - **301 vers `/photo-carte-identite/<ville-prioritaire-proche>`** : pour les 23 communes secondaires, via la table `nearestPriorityCityMap` (ex. `oullins` → `brignais`, `yzeron` → `thurins`).

---

## 5. Mots-Clés & Optimisations SEO en Place (issus de la GSC)

L'analyse des requêtes Google Search Console (site + appli `ididemWebApp`) a guidé les balises actuelles :
- **« Photographe »** : intégré dans le `<title>` et la `<meta description>` de l'accueil et des 16 pages villes (fort volume sur `photographe monts du lyonnais`, `photographe identité brignais`, `photographe autour de moi`).
- **« Numérique » & « E-photo ANTS »** : présents dans les descriptions (`e-photo numérique ANTS`) pour capter les recherches autour du permis de conduire et du titre de séjour.
- **« Bébé & enfant »**, **« titre de séjour »**, **« carte Vitale (sécurité sociale) »** et **« Monts du Lyonnais »** : intégrés dans les balises `<meta description>` et la description principale de `photo-carte-identite` (`src/lib/data/intentions.js`).

---

## 6. Prestations & Tarifs (`src/lib/components/Services.svelte`)

1. **e-Photo ANTS** (Permis & Titre de séjour) — `16 €`
2. **Identité Officielle** (Passeport, CNI, Carte Vitale) — `15 €`
3. **Spécial Bébé & Enfant** (Moins de 5 ans, 30 min) — `19 €`
4. **Visas Officiels** (USA, Inde, Chine, Canada…) — `17 €`
5. **Portrait Pro & CV** (LinkedIn & CV, 1 fichier HD) — `89 €`
6. **Studio à domicile** (Déplacement + impression sur place, idéal PMR) — `49 €`
7. **Artistique** (Portrait, Portfolio, produits) — `À partir de 249 €`, avec slider automatique des photos du portfolio (`src/lib/assets/Capture_Photo_fabienMarceau/`) et lightbox plein écran au clic.

---

## 7. Règles à Respecter pour Toute Intervention Future

- **Pour ajouter/retirer une commune** : modifier uniquement `isPriority: true` (et `dist`, `localContext`, `nearestPriorityCityMap`) dans `src/lib/data/villes.js`. Tout le reste (`entries()`, `sitemap.xml`, `LocalHub.svelte`, redirections 301) se met à jour automatiquement.
- **Ne pas recréer de pages par intention** (`/photo-passeport/...`, `/photo-identite-ants/...`) sans raison forte : cela recréerait de la cannibalisation. Enrichir plutôt les textes des 16 pages consolidées.
- **Favicon** : toutes les balises `<link rel="icon">` sont déclarées **uniquement dans `src/app.html`** (ne pas en remettre dans `+layout.svelte`, cela créait un doublon). Google exige un carré dont le côté est un **multiple de 48 px** : ne jamais redescendre sous 48x48 et régénérer la gamme depuis `static/favicon.svg` (`magick -density 384 favicon.svg -resize 512x512 favicon-512.png`, puis déclinaisons 192/96/48, `favicon.ico`, `apple-touch-icon`).
- **Toujours vérifier le build** avec `npm run build` avant déploiement.
