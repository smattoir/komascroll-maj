# KomaScroll pour iPhone et iPad

Lis des articles, romans, forums, mangas et manhwas dans Safari à ton rythme. KomaScroll fait défiler la page et garde tes profils de lecture. Tu peux aussi traduire un passage sélectionné ou lire une bande dessinée avec les bulles traduites sur les images.

Tu trouveras ici le script prêt à installer et ses mises à jour.

## Installer

1. Installe l’application gratuite **Userscripts** depuis l’App Store et ouvre-la une fois.
2. Dans les réglages de l’iPhone → Apps → Safari → Extensions, active **Userscripts** et autorise-la sur tous les sites : la traduction en a besoin.
3. Ouvre [ce lien](https://raw.githubusercontent.com/smattoir/komascroll-maj/main/komascroll.user.js) dans Safari. Du code s’affiche, c’est normal : touche le bouton à gauche de l’adresse, puis **Userscripts** (accepte si Safari demande l’accès au site), **Tap to install** et, tout en bas, **Install**.
4. Ouvre une page et touche **KS** au bord de l’écran. Utilise le triangle pour démarrer ou mettre en pause. Les deux curseurs ouvrent les réglages.

Pour mettre à jour, refais l’étape 3 avec **Tap to re-install**, puis recharge la page. Garde un seul fichier nommé `komascroll.user.js` dans le dossier Userscripts. Tes réglages sont liés à ce nom.

## Lire avec la 2.5

- Dans **Réglages → Lecture**, fais glisser la liste pour choisir **Article**, **Roman**, **Manga**, **Webtoon** ou **Lecture nocturne**. La mise à jour conserve tes profils actuels et ajoute les nouveaux à la suite.
- Quand tu reviens au début d’un article, **Reprendre** recherche le paragraphe que tu lisais. La position reste exploitable si une image s’est chargée au-dessus. Si le passage a disparu, KomaScroll utilise ta progression.
- Les options de chapitres, d’images et de barre sont dans les **Réglages avancés** de chaque onglet concerné.

## Traduire dans la page

Surligne quelques mots et touche **Sur la page**. Pour plusieurs paragraphes, ouvre **Réglages → Traduction → Texte de la page → Choisir**, touche les passages, puis confirme avec **Traduire**. La flèche déplace la barre si elle masque du texte. Tu peux choisir jusqu’à 12 paragraphes, dans la limite de 5 000 caractères et de 32 fragments de texte.

Dans **Traduction**, **Voir l’original** et **Voir la traduction** permettent de comparer sans nouvel envoi. **Rétablir tout** remet les phrases d’origine et oublie le résultat. Tu peux aussi recharger la page.

## Traduction et données

- Le défilement fonctionne sans clé de traduction. La reprise conserve la position et des empreintes du texte, sans recopier les paragraphes.
- Le texte demandé est envoyé au service de traduction choisi. En cas d’indisponibilité, un service de secours peut recevoir le même texte, dont MyMemory ou un service pour lequel tu as ajouté une clé. Le site peut lire le texte traduit affiché dans sa page. Pour une image, utilise les ciseaux.
- Sur une bande dessinée, touche la bulle pour activer la traduction automatique sur le site. Selon les réglages, des extraits d’images et des textes peuvent être envoyés à OCR.space, Gemini ou Google. Gemini peut aussi recevoir les dialogues récents et les corrections retenues pour la série ou le site.
- Quand la traduction automatique est active, KomaScroll peut préparer les premières images du chapitre suivant. Cela utilise des données et du quota de traduction. Tu peux le désactiver dans **Réglages → Traduction → Préparer le chapitre suivant**.
- Pour modifier une traduction, garde le doigt sur une bulle, puis choisis **Comparer** et **Corriger**. **Effacer les traductions** supprime le cache et le carnet de corrections.

La police des bulles, contenue dans le script, est [Shantell Sans](https://shantellsans.com) (Copyright 2022 The Shantell Sans Project Authors), sous licence libre [SIL Open Font License 1.1](https://openfontlicense.org), jointe dans [`OFL-ShantellSans.txt`](./OFL-ShantellSans.txt).
