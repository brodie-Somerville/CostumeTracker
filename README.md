# Suivi des costumes — Chansons

Application Web autonome (un seul fichier `index.html`) pour suivre les costumes
du spectacle **Chansons** de Daniel Léveillé Danse, par étiquettes QR.

Chaque article (vêtement, chaussures, accessoire) porte un identifiant unique
du type `C-001`. L'application relie les articles aux interprètes et aux
segments du spectacle (Intro, Première partie, Deuxième partie), puis permet de
scanner les articles à des points de contrôle pour savoir ce qui est présent,
manquant, à laver ou à réparer.

## Contenu du dépôt

- `index.html` — l'application complète : données des costumes intégrées
  (89 articles), lecteur QR jsQR intégré au fichier, photos des articles.
  Aucune dépendance externe.
- `README.md` — ce fichier.
- `LICENSE-jsQR.txt` — licence du lecteur QR jsQR, intégré à `index.html`.

## Déploiement sur GitHub Pages

1. Créer un dépôt GitHub (par exemple `suivi-costumes`).
2. Téléverser les trois fichiers à la racine du dépôt.
3. Ouvrir **Settings → Pages**.
4. Sous « Build and deployment », choisir **Deploy from a branch**,
   branche **main**, dossier **/ (root)**, puis **Save**.
5. Après une minute environ, l'application est en ligne à l'adresse
   `https://VOTRE-NOM.github.io/suivi-costumes/`.

Pour mettre à jour : remplacer `index.html` dans le dépôt par la nouvelle
version (même nom), valider (commit), attendre le redéploiement.

## Installation sur le téléphone

1. Ouvrir l'adresse GitHub Pages dans **Safari** (iPhone) ou **Chrome**
   (Android) — pas dans le navigateur intégré d'une autre application.
2. Autoriser l'accès à la **caméra** quand le navigateur le demande
   (nécessaire pour scanner les codes QR; la caméra exige une adresse HTTPS,
   ce que GitHub Pages fournit).
3. Ajouter à l'écran d'accueil : Safari → Partager → « Sur l'écran
   d'accueil »; Chrome → menu ⋮ → « Ajouter à l'écran d'accueil ».
4. Tester un scan sur une étiquette avant le jour du spectacle.

## Utilisation — points de contrôle

Onglets : **Réglages**, **Scanner**, **Tableau**, **À traiter**.

1. Dans **Réglages**, choisir le spectacle, la date et le point de contrôle :
   Pré-show, Intro prête, Première partie prête, Deuxième partie prête,
   Post-show.
2. Dans **Scanner**, scanner chaque article (caméra en direct, photo du code,
   saisie manuelle du code, ou lecteur Bluetooth/USB qui tape l'identifiant).
   Le résultat indique OK, à laver, à réparer ou introuvable, avec la photo
   de l'article quand elle existe.
3. Le **Tableau** montre l'état de chaque interprète : PRÊT, PAS COMMENCÉ ou
   « n MANQUANTS », avec les articles manquants.
4. **À traiter** regroupe les articles manquants et les signalements
   (lavage / réparation).

On scanne aux points de contrôle, pas à chaque changement rapide : c'est ce
qui garde le système utilisable en coulisses. Les musiciens ne changent pas
de costume : ils ne sont contrôlés qu'en Pré-show et Post-show.

## Scans, export CSV et fusion

- Les scans sont enregistrés **dans le navigateur de chaque téléphone**
  (stockage local) : ils survivent au rechargement de la page, mais ne sont
  **pas synchronisés** entre appareils.
- Idéalement, un téléphone par point de contrôle.
- Après le spectacle, exporter les scans depuis **À traiter**
  (« Exporter les scans (CSV) ») sur chaque téléphone, puis combiner les
  fichiers CSV pour l'historique.

## Mise à jour des données

Les données (articles, tenues, distribution) sont intégrées à `index.html`.
Toute modification passe par le classeur maître `Suivi_Costumes_v2.xlsx` :
demander à Giuseppe de régénérer `index.html` à partir du classeur à jour,
puis remplacer le fichier dans le dépôt comme ci-dessus. Ne pas modifier les
données directement dans `index.html`.

## Confidentialité

Si le dépôt GitHub est **public**, l'application, la liste des costumes, les
photos et les prénoms des interprètes sont visibles par quiconque connaît
l'adresse. Toute personne ayant l'adresse peut ouvrir la page. Pour limiter
l'exposition, utiliser un dépôt privé avec GitHub Pages (selon le forfait) ou
un hébergement protégé. Aucune donnée de scan ne quitte le téléphone, sauf
l'export CSV manuel.

## Licence tierce

La lecture des codes QR utilise **jsQR** (Copyright © Cosmo Wolfe et
contributeurs, https://github.com/cozmo/jsQR), intégré directement dans
`index.html` et distribué sous licence Apache 2.0 — voir
`LICENSE-jsQR.txt`.
