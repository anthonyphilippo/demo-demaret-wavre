# Intégration WordPress / Divi — Horlogerie Bijouterie Demaret

Maquette statique (démo). Voici comment la transposer proprement dans WordPress + Divi.

## 1. Design system → Options du thème
Reporter les variables CSS de `assets/css/style.css` (`:root`) dans Divi :
- **Couleurs** : Or `#b8924a` / Or clair `#d4b574` / Noir `#14110d` / Ivoire `#faf7f0` / Crème `#f1ebdd`
- **Typo** : Titres = *Playfair Display* (600/700) · Texte = *Inter* (400/500/600)
- Boutons : fond or, texte noir, majuscules + interlettrage `0.14em`

## 2. Header / Footer → Theme Builder
Le header et le footer sont **identiques sur toutes les pages** → les recréer une seule fois dans **Divi → Theme Builder** (en-tête global + pied de page global).
- Header sticky + n° de téléphone à droite (`white-space:nowrap` pour qu'il reste sur une ligne).
- Menu mobile hamburger ≤ 1024 px (géré nativement par Divi).

## 3. Sections → Modules Code ou natifs
Chaque `<section>` est autonome et peut devenir une section Divi :
- Hero → section pleine largeur, image de fond + overlay sombre, titre + 2 boutons.
- Grilles produits/services → **Blurb** ou **Blog/Portfolio**, ou module **Code** en collant le HTML de la carte.
- Split image/texte → ligne 2 colonnes.
- Le plus simple pour conserver le rendu exact : module **Code** par section.

## 4. Pages à créer
`Accueil` · `Bijouterie` · `Horlogerie` · `Services` · `Contact` — reprendre `<title>` et `<meta description>` de chaque fichier dans Yoast/RankMath.

## 5. Images
- **Montres** : photos de modèles Victorinox issues de Wikimedia Commons (libres) → à **remplacer par vos vraies photos de stock**.
- **Bijoux** : visuels d'illustration (Wikimedia + Unsplash) → à remplacer par vos pièces.
- **Décors** (atelier, showroom) : Unsplash → remplaçables par des photos de la boutique de Wavre.
- ⚠️ Toutes les images sont en lien externe (CDN) : pour la prod, **les ré-uploader dans la médiathèque WordPress**.

## 6. Formulaire de contact
Le formulaire est une **démo** (`onsubmit` JS). En prod : module **Contact Form** Divi ou plugin (WPForms / Fluent Forms) relié à `horlogeriebijouterie.demaret@gmail.com`.

## 7. Carte
Iframe Google Maps centrée sur *Place A. Bosch 11, 1300 Wavre* → remplaçable par le module **Map** Divi (clé API) ou conserver l'iframe.

## 8. À valider avec le client avant prod
- Charte graphique / logo officiels (cf. règle « brand first »).
- Vraies photos produits, prix réels, textes définitifs.
- Liste exacte des marques encore distribuées.
- Mentions légales, politique de confidentialité, cookies.
