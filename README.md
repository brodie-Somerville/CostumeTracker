# Suivi des costumes

Application web pour suivre les costumes le jour du show : scan des étiquettes QR (caméra en direct, photo ou scanner Bluetooth), tableau par interprète, liste des articles manquants et export CSV.

## Publier avec GitHub Pages
1. Sur github.com, créez un dépôt (**New repository**), par exemple `suivi-costumes`.
2. **Add file → Upload files** : glissez `index.html`, `jsQR.js`, `LICENSE-jsQR.txt` et `README.md`, puis **Commit changes**.
3. **Settings → Pages** : *Source* = **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après une ou deux minutes, l’application est disponible à `https://VOTRE-NOM.github.io/suivi-costumes/`.
5. Ouvrez cette adresse dans Safari ou Chrome sur le téléphone, autorisez la caméra, puis ajoutez la page à l’écran d’accueil.

## Notes
- Un dépôt **public** rend la page, la liste des articles et les prénoms des interprètes visibles par tous ceux qui ont l’adresse. Les pages GitHub Pages d’un dépôt privé exigent un forfait payant.
- Les scans sont enregistrés dans le navigateur de chaque téléphone (pas de synchronisation entre téléphones). Utilisez **À traiter → Exporter les scans (CSV)** pour les regrouper.
- Les données (articles, tenues, distribution) sont dans la constante `D` au début du script de `index.html`. Pour les mettre à jour, remplacez le fichier par une nouvelle version.
- Bibliothèque de lecture QR : [jsQR](https://github.com/cozmo/jsQR) 1.4.0 (licence Apache-2.0, voir `LICENSE-jsQR.txt`).
