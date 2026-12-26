# KomaScroll pour iPhone et iPad

Lis des articles, romans, forums, mangas et manhwas dans Safari à ton rythme. KomaScroll fait défiler la page et garde tes profils de lecture. Tu peux aussi traduire un passage sélectionné ou lire une bande dessinée avec les bulles traduites sur les images.

Tu trouveras ici le script prêt à installer et ses mises à jour.

## Installer

1. Installe l’application gratuite **Userscripts** depuis l’App Store et ouvre-la une fois.
2. Dans les réglages de l’iPhone → Apps → Safari → Extensions, active **Userscripts** et autorise-la sur tous les sites : la traduction en a besoin.
3. Ouvre [ce lien](https://raw.githubusercontent.com/smattoir/komascroll-maj/main/komascroll.user.js) dans Safari. Du code s’affiche, c’est normal : touche le bouton à gauche de l’adresse, puis **Userscripts** (accepte si Safari demande l’accès au site), **Tap to install** et, tout en bas, **Install**.
4. Ouvre une page et touche **KS** au bord de l’écran. Utilise le triangle pour démarrer ou mettre en pause. Les deux curseurs ouvrent les réglages.

Pour mettre à jour, refais l’étape 3 avec **Tap to re-install**, puis recharge la page. Garde un seul fichier nommé `komascroll.user.js` dans le dossier Userscripts. Tes réglages sont liés à ce nom.

## Traduction et données

- Le défilement fonctionne sans clé de traduction. Pour traduire un passage, sélectionne le texte ou utilise les ciseaux sur une image.
- Sur une bande dessinée, touche la bulle pour activer la traduction automatique sur le site. Selon les réglages, des extraits d’images et des textes peuvent être envoyés à OCR.space, Gemini ou Google. Gemini peut aussi recevoir les dialogues récents et les corrections retenues pour la série ou le site.
- Quand la traduction automatique est active, KomaScroll peut préparer les premières images du chapitre suivant. Cela utilise des données et du quota de traduction. Tu peux le désactiver dans **Réglages → Traduction → Préparer le chapitre suivant**.
- Pour modifier une traduction, garde le doigt sur une bulle, puis choisis **Comparer** et **Corriger**. **Effacer les traductions** supprime le cache et le carnet de corrections.

La police des bulles, contenue dans le script, est [Shantell Sans](https://shantellsans.com) (Copyright 2022 The Shantell Sans Project Authors), sous licence libre [SIL Open Font License 1.1](https://openfontlicense.org), jointe dans [`OFL-ShantellSans.txt`](./OFL-ShantellSans.txt).
