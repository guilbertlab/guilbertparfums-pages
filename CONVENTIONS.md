# Conventions · Site Guilbert Parfums

Site officiel Astro sur `https://www.guilbertparfums.com` (Netlify, ex-landing Google Ads),
cible France entière, conversion = audit olfactif offert.

## Stack
- Astro (latest) + Tailwind CSS v4 (config CSS-first `@theme` dans `src/styles/global.css`)
- GSAP + ScrollTrigger pour les animations
- Netlify Forms pour la capture (form unique `name="audit"`, soumission AJAX + fallback natif)
- Police de marque : **Arpona** (`public/fonts/`), titres en `font-display`

## Règles d'écriture (non négociable)
- **Jamais de tiret cadratin `—` ni demi-cadratin `–`** nulle part (copy, alt, commentaires).
  Utiliser `·`, `:`, `,`, `(...)` ou un point selon le cas.
- **Voix de marque toujours « nous » + vouvoiement** du visiteur. Jamais « on » en voix
  de marque (aligné sur guilbertparfums.com). Les citations clients peuvent rester naturelles.
- **Numéro affiché en clair** (demande client) : 07 66 58 72 13. Coordonnées, URL Hestia
  et réseaux sociaux centralisés dans `src/lib/site.ts` : ne jamais les recopier en dur.
- **Cible France entière.** Le showroom parisien est une option, jamais une obligation.
  Mentionner « partout en France », « à distance ou au showroom ».
- **Style direct** : phrases concrètes, pas de triplets vides, pas de verbes marketing
  type « transformer », « révéler », « sublimer ».

## Design system
- **Fond blanc pur** (`#ffffff`). Surfaces/cartes : `--color-ivory-50` (`#f7f6f4`).
- **Tous les boutons en noir** (`--color-ink`, hover `#000`). Sur sections sombres
  (`--color-ink`), boutons en blanc texte noir.
- **Bordeaux réservé à 3 accents uniquement** : prix « À partir de 65 € » (Offer.astro),
  grand guillemet `«` (Testimonials.astro), rail de progression (Process.astro).
  Tout autre accent en noir / gris neutre.
- **`border-radius: 0` partout** (angles vifs, style du site officiel). Forcé en global
  dans `global.css`. Ne pas réintroduire de `rounded-*`.
- Sections sombres volontaires : `WhyUs` et `FinalCta` (rupture de rythme).

## Conversion
- Le formulaire complet (nom, email, téléphone, secteur ; pas de champ message) est
  dans le **Hero**. Le conteneur du formulaire porte `id="contact"`. Form unique, pas
  de doublon Netlify.
- **CTA principal = devis** (objectif : remplir le formulaire). Boutons de section et
  bouton flottant : « Demander mon devis gratuit » ; bouton du formulaire : « Demander mon
  devis ». Casse stricte : première lettre majuscule, reste minuscule, jamais `uppercase`.
  Tous pointent vers `#contact`, sauf le bouton de soumission lui-même.
- **Exception Header** (fond blanc, logo centré) : à gauche « Devis gratuit » (noir,
  `#contact`, visible partout) + « Je crée mon parfum » (contour, vers Hestia, nouvel
  onglet, desktop uniquement) ; à droite icônes mail et téléphone.
- **Secteurs** (`Industries.astro`) : carrousel placé juste sous le Hero.
- **Hero** : H1 unique « Spécialiste de la diffusion de parfums pour les professionnels »
  (mot-clé Ads conservé) + sous-titre + prix « À partir de 65 € par mois » (repris de la
  maquette client). Les autres sections sont
  en `<h2>`. Pour les annonces Ads, le H1 peut être remplacé par `?title=Mon-titre`.
- Soumission réussie → redirection vers `/merci` (page de confirmation, support du
  tag de conversion Google Ads). Le form a `action="/merci"` (fallback sans JS) et
  le handler AJAX fait `window.location.assign("/merci")`. Erreur → message inline,
  pas de redirection.
- **Exception Showroom** (`Showroom.astro`, ancre `#showroom`) : CTA « Venez nous
  rencontrer » en `mailto:contact@guilbertparfums.com` (objet + corps préremplis) pour
  1 heure de découverte olfactive offerte au showroom (34 avenue des Champs-Élysées,
  75008 Paris). Rendez-vous demandé par email, confirmé par Guilbert en retour par email.
  Toujours rappeler que l'audit se fait aussi à distance.
- **Hestia** (assistant IA, projet séparé sur Vercel, `HESTIA_URL`) : CTA secondaire
  « Je crée mon parfum » dans le Header (desktop) et dans le footer (`FinalCta`).
  `Simulator.astro` (« Essayer le simulateur ») existe mais n'est pas monté sur la page.
- **Page `/Hestia`** : cible des QR codes imprimés. URL avec H majuscule, ne jamais la
  renommer. Reproduit l'ancienne page (titre et bouton « Créer votre parfum » en
  majuscules, vidéo `public/videos/hestia-intro.mp4`), en `noindex`.

## SEO (site officiel)
- Pages indexables par défaut (`noindex` uniquement sur `/merci` et `/Hestia`).
- Canonique et `og:url` générées dans `Layout.astro`, avec slash final (Netlify redirige
  en 301 vers la version avec slash). Liens internes avec slash final.
- `src/pages/sitemap.xml.ts` : liste à tenir à jour à chaque nouvelle page indexable.
  `public/robots.txt` pointe dessus.
- `public/llms.txt` : résumé factuel de l'offre pour les moteurs IA, à mettre à jour si
  l'offre, les tarifs ou les coordonnées changent.
- `public/_redirects` : 301 des anciennes URL WordPress (`/contact`, `/a-propos`, boutique,
  blog…) vers les nouvelles pages.
- **Cookies** : Consent Mode v2. Refus par défaut posé dans `Layout.astro` avant GTM,
  bandeau `CookieBanner.astro` (choix stocké 6 mois dans `localStorage`, clé
  `gp-consent`), événement `consent_update` dans le dataLayer. Les liens
  `[data-cookie-settings]` rouvrent le bandeau. Dans GTM, tout tag non Google doit avoir
  une condition de consentement.
- Pages légales via `LegalLayout.astro` : `/mentions-legales` (site) et
  `/politique-confidentialite` (application mobile de pilotage des diffuseurs).

## Vérification après modification
- `npm run build` sans erreur.
- Dans `dist/` : aucun `—`, aucune trace de l'ancien numéro (06 86 53 74 97),
  `form name="audit"` une seule fois, fond blanc.
- Validation visuelle sur localhost.
