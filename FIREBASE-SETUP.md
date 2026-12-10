# Pilote costumes Firebase — guide de mise en service

Démo : https://brodie-somerville.github.io/CostumeTracker/firebase-pilot/
(tracker actuel inchangé à la racine du même dépôt)

En **mode démo** (config vide), l'app contient les 89 articles réels de
Chansons et tout fonctionne sur l'appareil : ajout avec photo (caméra),
modification, statut, recherche/filtres, étiquette QR. Les données restent
dans le navigateur (IndexedDB) — rien n'est partagé.

## Passer en Firebase (partagé, en direct) — ~10 minutes, par Brodie

1. https://console.firebase.google.com → **Ajouter un projet** →
   nom `dld-costumes` (ou autre), Google Analytics : désactiver (inutile).
2. **Authentication** → Commencer → onglet **Sign-in method** →
   activer **E-mail/Lien e-mail** (Email link), enregistrer.
   Onglet **Settings → Authorized domains** : ajouter
   `brodie-somerville.github.io`.
3. **Firestore Database** → Créer → mode **production** → région
   `northamerica-northeast1` (Montréal) si offerte, sinon `us-east1`.
   Onglet **Règles** : coller les règles ci-dessous, Publier.
4. **Storage** → Commencer → mode production → mêmes règles (ci-dessous).
   (Storage peut exiger le plan Blaze « pay as you go » sur les nouveaux
   projets; l'usage costumes reste dans le gratuit — mettre une alerte
   budget à 1 $ pour être tranquille.)
5. **Paramètres du projet** (engrenage) → **Vos applications** → icône Web
   `</>` → nom `costumes` → copier l'objet `firebaseConfig`.
6. Coller ces valeurs dans `FIREBASE_CONFIG` en haut du script de
   `firebase-pilot/index.html` (ou les envoyer à Giuseppe qui le fait),
   republier sur GitHub Pages.
7. Ouvrir l'app, entrer son courriel, cliquer le lien reçu. Au premier
   lancement, l'app propose d'importer les 89 articles dans Firestore.
   (Les 43 photos existantes restent dans la démo pour l'instant;
   Giuseppe peut les téléverser dans Storage ensuite.)

## Règles Firestore (à coller)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /items/{id} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## Règles Storage (à coller)

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /photos/{file} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Ces règles = toute personne connectée par lien courriel peut lire/écrire.
Pour restreindre à l'équipe, ajouter une liste de courriels autorisés :
`request.auth.token.email in ['brodie@dldanse.com', ...]`.

## Ce que Firebase ajoute vs démo

- Inventaire partagé en direct entre téléphones (onSnapshot)
- Connexion par lien courriel, accès réel (pas un mot de passe partagé)
- Photos dans Storage, hors-ligne Firestore (cache persistant, synchro au retour du réseau)
- Même projet réutilisable pour l'app de tournée (messagerie, guest list, push)
