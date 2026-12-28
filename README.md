# KomaScroll pour iPhone et iPad

Lis des articles, romans, forums, mangas et manhwas dans Safari à ton rythme. KomaScroll fait défiler la page et garde tes profils de lecture. Tu peux aussi traduire un passage sélectionné ou lire une bande dessinée avec les bulles traduites sur les images.

Tu trouveras ici le script prêt à installer et ses mises à jour.

## Installer

1. Installe l’application gratuite **Userscripts** depuis l’App Store et ouvre-la une fois.
2. Dans les réglages de l’iPhone → Apps → Safari → Extensions, active **Userscripts** et autorise-la sur tous les sites : la traduction en a besoin.
3. Ouvre [ce lien](https://raw.githubusercontent.com/smattoir/komascroll-maj/main/komascroll.user.js) dans Safari. Du code s’affiche, c’est normal : touche le bouton à gauche de l’adresse, puis **Userscripts** (accepte si Safari demande l’accès au site), **Tap to install** et, tout en bas, **Install**.
4. Ouvre une page et touche **KS** au bord de l’écran. Utilise le triangle pour démarrer ou mettre en pause. Les deux curseurs ouvrent les réglages.

Pour mettre à jour, refais l’étape 3 avec **Tap to re-install**, puis recharge la page. Garde un seul fichier nommé `komascroll.user.js` dans le dossier Userscripts. Tes réglages sont liés à ce nom.

## Lire avec la 2.6

- Dans **Réglages → Lecture**, fais glisser la liste pour choisir **Article**, **Roman**, **Manga**, **Webtoon** ou **Lecture nocturne**. La mise à jour conserve tes profils actuels et ajoute les nouveaux à la suite.
- Avec **Ce site**, une vitesse différente est retenue pour chaque site et chaque profil. **Tout le profil** modifie le réglage commun. **Rétablir la vitesse du profil** retire l’exception.
- En défilement continu, **Mon rythme** peut proposer une vitesse après trois ajustements conservés au moins six secondes en lecture. Touche **Adopter** si elle te convient. Désactiver cette option efface le compteur et la moyenne, qui restent hors des sauvegardes.
- Active **Guide de lecture** pour suivre le passage au centre. La flèche **Relire** revient au passage précédent en pause. **Ma place** te ramène au point de départ. Un défilement manuel ou un passage en arrière-plan empêche la reprise automatique.
- Pour lire une colonne, ouvre **Lecture → Zone de lecture → Choisir** et touche la zone qui défile. **Auto** rétablit la détection habituelle. Le défilement s’arrête si le panneau disparaît ou si tu en atteins le bas.
- Quand tu reviens au début d’un article, **Reprendre** recherche le paragraphe que tu lisais. La position reste exploitable si une image s’est chargée au-dessus. Si le passage a disparu, KomaScroll utilise ta progression.
- Les options de chapitres, d’images et de barre sont dans les **Réglages avancés** de chaque onglet concerné.

## Traduire dans la page

Surligne quelques mots et touche **Sur la page**. Pour plusieurs paragraphes, ouvre **Réglages → Traduction → Texte de la page → Choisir**, touche les passages, puis confirme avec **Traduire**. La flèche déplace la barre si elle masque du texte. Tu peux choisir jusqu’à 12 paragraphes, dans la limite de 5 000 caractères et de 32 fragments de texte.

Dans **Traduction**, **Voir l’original** et **Voir la traduction** permettent de comparer sans nouvel envoi. **Rétablir tout** remet les phrases d’origine et oublie le résultat. Tu peux aussi recharger la page.

## Reconnaissance locale de l’anglais

Sur une page HTTPS, active **Réglages → Traduction → Lire l’anglais sur cet appareil**. Userscripts télécharge une première fois environ 3 Mo de données anglaises depuis jsDelivr. KomaScroll en vérifie l’empreinte et les enregistre dans le stockage privé de Userscripts.

Les images restent sur l’appareil pour la reconnaissance. KomaScroll peut les redemander au site qui les héberge. Le texte reconnu part ensuite vers un service de traduction en ligne. En cas d’échec de la reconnaissance locale, KomaScroll laisse l’image sur ton appareil. Si la page bloque le moteur ou si les lettres sont très stylisées, certains passages peuvent rester illisibles.

Pour une photo ou une sélection reconnue sur cet appareil, la langue source passe à **Anglais**. Elle reste sur l’anglais si tu corriges le texte ou relances la traduction. Efface le texte pour retrouver ta langue habituelle.

La reconnaissance locale suspend la préparation du chapitre suivant. Si tu actives les bulles automatiques d’un site en mode local, elles s’arrêtent sur ce site quand tu désactives la reconnaissance locale. Réactive les bulles pour autoriser les services d’images en ligne.

## Relier KomaHub dans Safari

Cette fonction est facultative. Elle ne demande ni mot de passe ni clé à saisir dans KomaScroll.

1. Ouvre ta bibliothèque **KomaHub** dans Safari et connecte-toi si nécessaire. Sur la même page, ouvre **KS → Réglages → Plus → KomaHub**, puis touche **Vérifier**.
2. Contrôle l’adresse et le compte affichés, puis touche **Relier**. Privilégie HTTPS. Sur un serveur local en HTTP, le trafic n’est pas chiffré.
3. Sur chaque site dont tu veux partager les chapitres, ouvre **Plus → KomaHub → Autoriser ici**. Les autres sites restent à l’écart.
4. Retourne sur l’onglet KomaHub dans Safari. Il envoie les chapitres en attente à la bibliothèque liée. **Actualiser** relance l’essai si ta session avait expiré ou si le serveur était indisponible.

À partir de 70 % d’un chapitre reconnu, KomaScroll retient le titre, le numéro, l’adresse sans paramètres ni fragment et la progression. À 90 %, le chapitre est marqué lu. Les 100 derniers chapitres en attente restent dans Userscripts. Un changement de compte bloque l’envoi. **Arrêter ici** retire l’autorisation du site et ses entrées en attente. **Délier** efface l’association et toute la file locale après confirmation. Les chapitres déjà reçus par KomaHub sont conservés.

## Traduction et données

- Le défilement fonctionne sans clé de traduction. La reprise conserve la position et des empreintes du texte, sans recopier les paragraphes.
- Le texte demandé est envoyé au service de traduction choisi. En cas d’indisponibilité, un service de secours peut recevoir le même texte, dont MyMemory ou un service pour lequel tu as ajouté une clé. Le site peut lire le texte traduit affiché dans sa page. Pour une image, utilise les ciseaux.
- Sur une bande dessinée, touche la bulle pour activer la traduction automatique sur le site. En mode en ligne, OCR.space ou Gemini peuvent recevoir des extraits d’images et Google ou Gemini les textes reconnus. Gemini peut aussi recevoir les dialogues récents et les corrections retenues pour la série ou le site.
- Quand la traduction automatique est active, KomaScroll peut préparer les premières images du chapitre suivant. Cela utilise des données et du quota de traduction. Tu peux le désactiver dans **Réglages → Traduction → Préparer le chapitre suivant**.
- Pour modifier une traduction, garde le doigt sur une bulle, puis choisis **Comparer** et **Corriger**. **Effacer les traductions** supprime le cache et le carnet de corrections.

Le moteur de reconnaissance locale utilise [Tesseract.js-core 6.1.2](https://github.com/naptha/tesseract.js-core) et les [données anglaises de Tesseract](https://www.npmjs.com/package/@tesseract.js-data/eng/v/1.0.0). Le script contient les mentions de licence Apache 2.0 et Leptonica.

La police des bulles, contenue dans le script, est [Shantell Sans](https://shantellsans.com) (Copyright 2022 The Shantell Sans Project Authors), sous licence libre [SIL Open Font License 1.1](https://openfontlicense.org), jointe dans [`OFL-ShantellSans.txt`](./OFL-ShantellSans.txt).
