# BrendaSTYLE — Tissus & press-on nails

Site vitrine réalisé pour **BrendaSTYLE**, boutique de tissus wax, satin et press-on nails à Adidogomé (Lomé, Togo). TikTok : [@brendastyle02](https://www.tiktok.com/@brendastyle02).

**En ligne : [dekopigold.github.io/brendastyle](https://dekopigold.github.io/brendastyle/)**

## Ce que fait le site

- Présente la boutique, ses tissus et ses press-on nails
- Sélection de produits filtrable (tissus, press-on nails)
- Commande par WhatsApp : les articles choisis s'ajoutent à « Ma commande », puis un message prérempli part sur WhatsApp. Chaque article a aussi un bouton « Demander le prix »
- Prise de rendez-vous (section « Rendez-vous », juste sous le bandeau et les engagements) : nom, téléphone ou e-mail, service, date, heure et message. Le site n'a pas de serveur, donc la demande part sur WhatsApp, déjà rédigée, comme les commandes. Brenda confirme le créneau en réponse. Les services et les créneaux (9h à 18h, toutes les 30 min) sont à ajuster dans `index.html` selon ses horaires réels

## À compléter avec Brenda

Le catalogue (noms de produits) est un exemple, et les prix ne sont pas affichés. Quand elle les confirme, les ajouter dans les cartes `.prod-card` de `index.html`. Le numéro WhatsApp de Brenda (+228 93 15 03 89) est utilisé partout : un clic dessus, sur « Commander » ou sur « Demander le prix » ouvre WhatsApp.

## Technique

Site statique, un seul `index.html` (CSS et JS en ligne), responsive, hébergé sur GitHub Pages. Les images optimisées sont dans `images/web/` ; les originaux sont dans `images/`.
- Animations : `css/animations-pme.css` et `js/animations-pme.js` (sans bibliothèque, environ 4 Ko compressés), réglés sur la balise `<script>` en bas de `index.html`. Ajoutés : bouton magnétique, halo doré et carte inclinée (produits et univers), menu déroulant « Collection » (Tissus, Press-on nails ; sur téléphone les liens restent dans la barre), boutons qui s'enfoncent à l'appui, bouton retour en haut. Les effets liés à la souris ne tournent que sur ordinateur ; rien ne bouge si le téléphone demande moins d'animations. Le reste (curseur, menu collant, apparition, défilement doux, survol) existait déjà.

## Crédits photo

Portraits de Brenda (accueil et « Notre histoire ») : photos fournies par Brenda. Photos de press-on nails et de tissus rayés : fournies pour le site.

Autres photos [Unsplash](https://unsplash.com/) (licence Unsplash, usage commercial permis) :

- Tissus wax : [Albert Luphahla](https://unsplash.com/photos/93wNLY3fjFA)
- Press-on nails : [Reece van der Merwe](https://unsplash.com/photos/F_JclIZa4D8)
- Wax bleu : [Barney Goodman](https://unsplash.com/photos/jjWXuu3Ewhg)
- Wax rouge : [WyteShot](https://unsplash.com/photos/Q43GOm-D06k)
- Nail art : Kingsley Hemans ; vernis : Pure Julia

## Réalisation

[Pierre Kossi DEGBOEVI](https://pierredegboevi.com/)
