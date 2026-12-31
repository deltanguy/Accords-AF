# Accords IA, version 100 % iPad : installation

Cette application fonctionne entièrement dans l'iPad : vos accords, l'index de recherche et l'IA y restent.
Elle est gratuite, sans abonnement, et n'a jamais besoin d'être réinstallée.

## Ce qu'il faut savoir avant de commencer

- **iPad :** iPadOS 26 ou plus récent, avec Safari. L'IA utilise WebGPU, apparu dans cette version.
- **Hébergement :** il sert uniquement à mettre à disposition le *code* de l'appli, jamais vos accords.
  On utilise GitHub Pages, qui est gratuit.
- **Téléchargements :** la première fois, l'appli télécharge sa bibliothèque PDF (environ 1 Mo) et, si vous activez l'IA,
  le modèle (1,3 à 2,5 Go, à faire en Wi-Fi). Ensuite, elle fonctionne même hors ligne.
- **Confidentialité :** un verrou technique (la ligne « Content-Security-Policy » en haut de `index.html`) interdit à
  la page de se connecter à tout autre serveur que ceux qui fournissent le code et le modèle. Aucun accord ne peut donc
  être envoyé à l'extérieur.

## 1. Mettre l'appli en ligne (une fois, environ 10 minutes, depuis l'iPad)

1. Dans l'app **Fichiers**, touchez `accords-ipad.zip` pour le décompresser.
2. Dans Safari, créez un compte gratuit sur **https://github.com**.
3. Touchez **+ → New repository**. Donnez-lui un nom, par exemple `accords-ia`, laissez-le **Public** et cochez « Add a README file ».
   Touchez **Create repository**.
   *(Le code de l'appli sera visible publiquement, mais il ne contient aucune donnée. Vos accords ne sont jamais mis sur GitHub.)*
4. Dans le dépôt, touchez **Add file → Upload files**, puis sélectionnez les 6 fichiers du dossier décompressé :
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` et `apple-touch-icon.png`.
   Touchez **Commit changes**.
5. Allez dans **Settings → Pages**. Sous « Branch », choisissez **main** et **/(root)**, puis **Save**.
6. Patientez 1 à 2 minutes. L'adresse de votre appli s'affiche en haut de la page, par exemple
   `https://votre-nom.github.io/accords-ia/`.

## 2. Installer l'appli sur l'iPad

1. Ouvrez cette adresse dans **Safari**.
2. Touchez **Partager → Sur l'écran d'accueil**, en gardant « Ouvrir comme app web » activé.
3. **Important :** ouvrez ensuite l'appli **depuis son icône**, et importez vos accords à partir de là.
   L'appli installée a son propre espace de stockage, séparé de celui de Safari.

## 3. Utiliser l'appli

- **Onglet Accords → Importer des accords** : sélectionnez vos PDF, Word (.docx) ou .txt dans Fichiers. Vous pouvez en
  choisir plusieurs à la fois. À la fin, un bilan compte tous les fichiers choisis :
  importés, doublons, déjà importés, en erreur.
  - *Doublon :* même contenu qu'un accord déjà présent, même sous un autre nom. Il n'est pas importé, et les deux noms sont affichés.
  - *Même nom, contenu différent :* les deux accords sont gardés, avec leur taille, leur nombre de pages et leur ressemblance.
    Un bouton permet de supprimer l'ancien.
  - *Texte presque identique* (autre scan, autre version) : l'accord est importé et signalé « doublon à vérifier » dans la liste.
  - *Astuce :* si vous nommez les fichiers `AAAA-MM-JJ Titre.pdf`, la date sera fiable.
  - Les pages scannées (des images sans texte) ou dont le texte est inexploitable sont signalées. Le bouton
    **Lire les pages scannées** les convertit en texte sur l'appareil, sans rien envoyer. La première fois, il télécharge
    le lecteur (environ 55 Mo). Comptez plusieurs secondes par page, et gardez l'appli ouverte.
  - Après lecture, une fiabilité est affichée et les pages encore difficiles sont listées. Dans un document ouvert,
    **Texte lu** montre ce que l'appli a compris de la page. L'écriture manuscrite n'est pas reconnue.
  - Avant de vous solliciter, l'appli vérifie chaque mot. Un mot inconnu est corrigé si une lettre ressemblante, un accent ou un
    espace manquant donne un mot français qui convient à la phrase. En cas de doute, un second lecteur relit l'image. Un nombre
    n'est jamais corrigé automatiquement. **Revoir** montre ce qui a été modifié.
  - Une page bien lue n'est jamais relue. La lecture est enregistrée au fur et à mesure et reprend où elle s'est arrêtée.
    **Revoir les lignes douteuses à l'image** ne relit que ces lignes, pas les pages.
  - Les numéros de renvoi vers une note sont écrits en petit : « plafond¹ », et « ¹ Plafond fixé par… » en bas de page.
  - **Contrôler tous les textes** passe le texte de tous les accords au dictionnaire et repère les phrases sans sens, même lues avec assurance.
  - **Exporter … fragment(s) pour Claude** crée des PDF avec, pour chaque fragment, l'image de 3 à 4 lignes de la page. Rien n'est envoyé : vous choisissez à qui donner ces fichiers. **Importer les réponses** met ensuite le texte à jour. Ne déposez jamais ces fichiers sur GitHub.
  - Les tableaux sont écrits en lignes et en colonnes, avec leurs titres. Pour les pages lues avant cette version, **Retrouver les tableaux et
    schémas** cherche les tableaux et ne relit que les pages qui en contiennent. Vos corrections sont gardées.
  - Un graphique ou un schéma est signalé dans le texte. Son image s'affiche sous la réponse et dans l'extrait. L'IA de l'appli ne voit pas les
    images : **Exporter … schéma(s) pour Claude** permet de les faire décrire, puis **Importer les réponses** ajoute les descriptions.
  - **Trier les schémas** les montre par planches de 60, dans l'ordre de l'export. Cliquez sur ceux à garder : les autres sont écartés, ne sont plus
    cités ni exportés, et leurs mots imprimés restent dans le texte. Un schéma écarté peut être rétabli.
  - Les signatures, logos et photos collés dans un PDF sont laissés de côté automatiquement.
  - **Voir les … passage(s) illisible(s) ou incertain(s)** liste ce qu'une réponse importée a déclaré illisible ou douteux (« [?] »).
  - « 1er » et les renvois de notes mal lus (« 1° janvier », « GK1o ») sont rétablis quand le contexte est sûr.
  - Les paraphes et signatures manuscrits sont retirés du texte. Les taches et symboles de graphique aussi. Les noms manuscrits lus près des signatures et les tout petits chiffres isolés restent dans le texte, sans être soumis à vérification. Une ligne sans mot reconnaissable (tampon, tache) est mise de côté. **Voir**, sous l'accord, permet de la corriger.
  - **Trancher les mots répétés** : un sigle ou un nom validé une fois est accepté dans tous les accords. Une correction aussi.
  - **Corriger les fragments douteux** affiche l'image de chaque ligne mal lue, avec son texte à corriger dessous. **Corriger toute la
    page** affiche la page à côté de son texte. Les corrections restent dans l'appli : elles sont perdues si l'accord est supprimé.
- **Socle et avenants** : le texte le plus ancien d'une famille est le socle, les plus récents sont rangés dessous. Le lien est
  déduit d'un texte presque identique, ou d'un avenant qui cite la date de l'accord. **Voir ce qui change** compare les articles.
  Si le classement est faux, corrigez-le avec **Date et lien**. Dans les réponses, un article modifié depuis est signalé.
- **Mode Extraits** : instantané et sans IA. Il affiche les passages concernés avec les mots-clés surlignés.
  Touchez un passage pour le lire en entier et ouvrir le document à la bonne page.
- **Mode Synthèse IA** : l'IA liste d'abord les informations nécessaires pour répondre (une règle, une grille, un taux…), les cherche une
  par une dans tous les accords et écarte les passages sans rapport. S'il en manque, elle choisit d'autres accords d'après leur titre et leur
  fiche. Elle répond ensuite : l'essentiel, l'explication, et selon la question un calcul, un tableau ou ce que les avenants ont changé.
  - Si la réponse n'est écrite nulle part mais que les données suffisent, elle la déduit et le dit. Sinon, elle nomme ce qui manque.
  - Les additions et multiplications de l'IA sont refaites par l'appli, et corrigées si besoin. Le choix des données reste à vérifier.
  - Une question de suite (« et en juillet ? », « continue ») tient compte de la précédente. Pour un nouveau sujet, posez une question complète.
  - Sous la réponse, une frise montre tous les textes de la famille, du texte de base au dernier avenant. Elle est établie par
    l'appli, pas par l'IA. Touchez une référence [S1] pour lire le passage.
  - Si la réponse s'appuie sur une page mal lue par l'OCR, un encadré orange le dit et propose de voir ou de corriger la page.
    Les chiffres de la réponse absents des textes lus sont aussi signalés.
  - Activez l'IA dans **IA & réglages** : le premier téléchargement prend plusieurs minutes, puis le chargement est rapide.
    Modèle conseillé : **Qwen 3.5 – 4 milliards** sur Mac (environ 2,5 Go), **2 milliards** sur un iPad de 8 Go.
- **Étude des accords** (onglet Accords, facultative) : l'IA rédige des fiches qui guident ensuite ses recherches. Deux boutons :
  - **Étude rapide : une fiche par accord** : une seule lecture par accord. Un texte court est lu en entier ; d'un texte long, l'IA lit
    le début, le sommaire et le début d'articles répartis dans tout le texte ; d'un avenant, les principaux articles modifiés, avant et après.
  - **Lecture intégrale (longue)** : tous les textes, partie par partie, pour des fiches plus fines. Elle peut durer de nombreuses heures.
  Les deux se mettent en pause, reprennent où elles s'étaient arrêtées et ne refont que ce qui a changé. Dans tous les cas, chaque question
  est cherchée dans le texte complet de tous les accords, avec ou sans fiche.
- **Onglet Examen** : l'IA répond à la suite à 12 questions, toujours les mêmes, pour voir si une mise à jour la fait progresser.
  - **Poser les 12 questions** peut prendre longtemps. L'examen se met en pause et reprend, même après fermeture de l'appli.
  - Ouvrez chaque question et notez la réponse avec cinq contrôles. Une réponse est réussie si les cinq sont bons.
  - **Relire les fiches d'échec** prépare un texte pour Claude : question, contrôle raté, nombre de passages et vos mots. Il ne contient aucune réponse,
    aucun extrait, titre ou montant d'accord. L'appli signale un nombre ou une phrase d'accord dans vos mots, mais n'envoie rien : relisez, puis copiez.

## Limites à connaître

- L'IA de l'iPad est **petite**. Elle synthétise correctement des règles simples, mais elle n'est pas fiable pour un
  raisonnement juridique complexe. **Vérifiez toujours les passages cités.**
- Si l'iPad manque d'espace, iPadOS peut effacer les données de l'appli. Gardez vos accords d'origine dans Fichiers
  pour pouvoir les réimporter.
- Pour mettre l'appli à jour, remplacez `index.html` sur GitHub. L'iPad récupère la nouvelle version à la prochaine
  ouverture avec Internet. Vos accords sont conservés.

## Enrichir la recherche

Dans `index.html`, la liste `SYNONYMES` associe des mots de question à des mots à chercher en plus
(RTT, mutuelle, astreinte…). Ajoutez-y les noms de vos primes et vos sigles internes.

## Composants de lecture

Le dossier `lecteur/` contient les modèles PP-OCRv6 (PaddleOCR, licence Apache 2.0), repris du paquet RapidOCR 3.10.1.
Il doit être mis en ligne avec `index.html`.

`lecteur/frequences.txt` donne la fréquence des mots français. Il est tiré de wordfreq 3.1.1 (Robyn Speer), données sous licence
CC BY-SA 4.0, qui s'appuient notamment sur Google Books Ngrams, Wikipédia, OpenSubtitles et SUBTLEX. Liste réduite et convertie en texte.
