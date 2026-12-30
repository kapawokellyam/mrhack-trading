# Mr Hack | Trading : le site

Site de la communauté Mr Hack | Trading. Pour l'instant, il a deux pages :

- **l'accueil** (`/`) présente la communauté, montre les prix en direct (or, EUR/USD, Bitcoin, widget TradingView comme sur la page XM) et mène vers chaque partie du site. Chaque page a le même menu en haut, et les liens vers toutes les pages en bas ;
- **les formations** (`/formations/`) : le programme en cinq étapes (bases, price action, SMC, gestion du risque, fondamental) et comment y accéder ;
- **les analyses** (`/analyses/`) : les indicateurs techniques en direct (widget TradingView) pour l'or, l'EUR/USD, le Bitcoin et le pétrole, le programme des analyses du canal et comment les lire ;
- **le calendrier économique** (`/calendrier-economique/`) : le widget gratuit de TradingView, en français, à l'heure du visiteur, filtrable par impact (fort, moyen et fort, toutes), puis comment le lire et les rendez-vous à connaître ;
- **l'inscription XM** (`/inscription-xm/`) : ouvrir un compte XM, bonus de bienvenue, graphique de prix en direct (TradingView), leçon liquidité, sweep et FVG, étapes d'inscription, formulaire pour envoyer son ID de compte et FAQ.

Adresse : https://mrhack-trading.pages.dev/ (Cloudflare Pages, mis à jour automatiquement à chaque modification poussée sur `main`). Les anciens liens `kapawokellyam.github.io/mrhack-trading/…` redirigent vers cette adresse.

L'adresse du site est écrite dans les trois fichiers HTML (aperçus de partage, liens officiels, page 404). Quand le site change d'adresse, il suffit de la remplacer partout.

## Fichiers

- `index.html` : la page d'accueil.
- `inscription-xm/index.html` : la page d'inscription XM (textes, styles et scripts).
- `404.html` : la page affichée quand une adresse n'existe pas.
- `og.png` : l'image affichée quand on partage un lien sur WhatsApp ou Telegram.
- `favicon.svg` : l'icône de l'onglet.

Une nouvelle partie du site sera un nouveau dossier avec son `index.html`, par exemple `calendrier/index.html` pour l'adresse `/calendrier/`.

## Modifier les liens de la page XM

En bas de `inscription-xm/index.html`, l'objet `C` regroupe :
- le nom de la marque ;
- le lien partenaire XM ;
- le canal Telegram et la chaîne WhatsApp ;
- le contact Telegram ;
- `numeroWhatsApp` : ton numéro au format international sans le +, utilisé par le bouton « Envoyer sur WhatsApp ».

Si tu changes de numéro, change-le aussi dans le lien `https://wa.me/…` du bouton. Le bloc du bonus reste affiché sans date de fin.

## Mise en ligne

Le site est fait de fichiers HTML, sans étape de construction. Chaque modification poussée sur `main` est mise en ligne automatiquement par l'hébergeur.

## Trafic du site

Les visites sont comptées par Cloudflare Web Analytics (gratuit, sans cookies) : le code est en bas de chaque page HTML, juste avant `</body>`. Une nouvelle page doit le reprendre. Pour voir le trafic : compte Cloudflare, Analytics & Logs, Web Analytics, puis mrhack-trading.pages.dev.
