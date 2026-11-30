# Site de Nouha Smaali — stratégie éditoriale & Substack

Site vitrine statique (HTML / CSS / JavaScript, sans dépendance ni build).

## Pages

| Fichier | Contenu |
| --- | --- |
| `index.html` | Home : hero manifeste, bande éditoriale, accompagnements, « Ce que je défends », témoignages, « Un peu plus sur moi », Calendly intégré |
| `accompagnement-construire.html` | Page détaillée « Construire ton média » (+ son propre Calendly) |
| `accompagnement-transformer.html` | Page détaillée « Transformer ton média » (+ son propre Calendly) |
| `a-propos.html` | Page « Un peu plus sur moi » (+ Calendly) |
| `mentions-legales.html` | Mentions légales |
| `politique-confidentialite.html` | Données personnelles, prestataires, cookies et exercice des droits |

## Voir le site en local

```bash
npx serve .          # ou : python3 -m http.server 8080
```

Puis ouvre http://localhost:3000 (ou :8080). Le site peut être déployé tel quel
sur Netlify, Vercel, GitHub Pages, OVH, etc.

## Typographie

- **TAN Meringue** → accent / signature (grands titres, mots mis en avant).
  Police auto-hébergée (`assets/fonts/tan-meringue.woff2`), préchargée dans le
  `<head>` de chaque page.
- **Literata** → éditorial (titres secondaires, citations, introductions).
- **Inter** → fonctionnel (texte, navigation, boutons, légendes).

Les couleurs sont définies en variables CSS en haut de `assets/css/style.css`
(`--forest`, `--cream`, `--terracotta`, `--slate`, `--ochre`… et leurs alias
`--paper`, `--ink`, `--accent`, `--blush`, `--butter`).

## Interactions

- **Tous les boutons « Parlons de ton média » / « Prendre rendez-vous »** pointent
  vers `#rendez-vous` : accès direct au Calendly intégré, sans défilement animé.
- **Carrousel des avis** (« Leurs retours sur mon travail ») façon « coverflow » :
  la carte du centre est mise en avant, ses voisines sont réduites et coupées par
  les bords de l'écran. Flèches, points, clic sur une carte de côté, glisser au
  doigt ou à la souris, trackpad (deux doigts), flèches du clavier ; défilement automatique toutes les 6 s en boucle
  (pause au survol, au clavier et hors écran). Pour ajouter un avis : copie un
  bloc `.carousel__slide` dans `index.html` et mets à jour les `aria-label`
  (« 1 sur 6 »…) — les points se créent tout seuls.
- **Menu burger** latéral, avec la page visible à côté (Échap ou clic à l'extérieur pour fermer, navigation clavier).
- **Apparitions au scroll** : le contenu reste visible par défaut. La classe
  `reveal-ready` n'active les animations qu'une fois l'observateur initialisé ;
  un script absent ou une initialisation défaillante ne masque pas les textes.
- **Calendly** : iframe directe (sans `widget.js`), chargée à l'approche de la
  section ; sa hauteur suit celle de la page Calendly (message
  `calendly.page_height`), donc pas de vide ni de défilement interne. URL à
  modifier dans l'attribut `data-url` de `.calendly-inline-widget`.
- **Trait de fond** (home, ≥ 768 px) : la ligne du hero (`#hero-thread`) est
  prolongée jusqu'au pied de page par `main.js`, un calque SVG par section.
- **Cookies & Google Analytics 4** (`assets/js/consent.js`) : GA n'est chargé
  qu'après « Accepter » ; le choix est gardé 6 mois. Tout élément portant
  `data-cookie-settings` rouvre le bandeau (pied de page, mentions légales).

## Images

Photos en WebP (ou JPG pour les petits avatars), dimensionnées pour leur taille
d'affichage (×2 pour les écrans Retina). Pour en ajouter une : exporte-la en
WebP qualité ~85, à environ deux fois sa largeur affichée, et renseigne
`width` / `height` sur la balise `<img>`.

## Structure

```
assets/
  css/style.css     styles (tokens, composants, responsive, ajustements)
  js/main.js        menu, scroll fluide, apparitions, Calendly, trait de fond
  js/consent.js     bandeau cookies + Google Analytics 4
  fonts/            TAN Meringue
  img/              photos (WebP/JPG), icônes
```

Les menus, en-têtes et pieds de page sont dupliqués dans chaque fichier HTML :
une modification de navigation est à reporter sur toutes les pages concernées.

## SEO et mise en ligne

- Domaine de référence : `https://nouhasmaali.com`, avec `/` comme URL de la home.
  Chaque page possède une URL canonique et des métadonnées Open Graph / Twitter.
- L'image de partage est `assets/img/poster-2.webp` (1408 × 736). Si le domaine ou
  l'image change, mettre à jour les URL absolues dans les métadonnées des pages.
- Publier aussi `sitemap.xml` et `robots.txt` à la racine du site. Ajouter chaque
  nouvelle page publique au sitemap avec son URL canonique.
- Après déploiement, vérifier les réponses HTTP, les redirections HTTPS / www,
  la compression et le cache chez l'hébergeur, puis soumettre le sitemap dans
  Google Search Console et mesurer les Core Web Vitals sur le site en ligne.
- La politique de confidentialité décrit les services visibles dans le code.
  Les réglages de conservation d'Analytics, les garanties contractuelles des
  prestataires et les pratiques de conservation des échanges sont à tenir à jour
  dans les comptes concernés et dans cette politique.
