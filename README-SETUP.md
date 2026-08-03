# Mise en place — Ddshop Courses

## 1. Créer le projet Firebase

1. Va sur https://console.firebase.google.com
2. "Ajouter un projet" → nomme-le (ex: `ddshop-courses`) → pas besoin de Google Analytics
3. Une fois le projet créé, clique sur l'icône **Web** (`</>`) pour ajouter une appli web
4. Donne-lui un nom (ex: `courses-web`), **ne coche pas** Firebase Hosting (tu utilises déjà GitHub Pages)
5. Copie l'objet `firebaseConfig` qui s'affiche — remplace les valeurs `"REMPLACE_MOI"` dans `index.html` par ces vraies valeurs

## 2. Activer l'authentification Google

1. Dans la console Firebase : **Build → Authentication → Get started**
2. Onglet **Sign-in method** → active **Google**
3. Choisis un email de support (le tien) → Enregistrer

## 3. Créer la base Firestore

1. **Build → Firestore Database → Create database**
2. Mode **production** (on gère les règles nous-mêmes juste après)
3. Choisis une région proche (`eur3` = Europe si disponible)

## 4. Règles de sécurité — restreindre à vous deux

Dans **Firestore Database → Rules**, remplace tout par (adapte les deux emails) :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null &&
        request.auth.token.email in [
          'ton.email@gmail.com',
          'email.de.ta.conjointe@gmail.com'
        ];
    }
  }
}
```

Sans cette règle, **n'importe quel compte Google connecté** pourrait lire/écrire vos listes. Publie ("Publier") après modification.

## 5. Héberger l'appli

Comme tu as déjà `ddschutz.github.io`, le plus simple :

1. Crée un dossier `courses/` dans ton dépôt GitHub Pages existant
2. Mets-y les 5 fichiers : `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`
3. Une fois poussé, l'appli sera sur `https://ddschutz.github.io/courses/`

**Important** : dans la console Firebase → Authentication → Settings → Authorized domains, ajoute `ddschutz.github.io` (sinon la connexion Google sera bloquée).

## 6. Installer sur vos téléphones

Ouvrez l'URL dans Chrome (Android) ou Safari (iOS) → menu → "Ajouter à l'écran d'accueil". L'appli s'ouvrira ensuite comme une appli native, sans barre d'adresse.

## Pour ajouter/renommer une liste plus tard

Dans `index.html`, cherche le tableau `const LISTS = [...]` et ajoute/modifie une ligne, ex :
```js
{ id: "jardinage", label: "Jardinage", color: "var(--c-jardinage)" },
```
(et ajoute la couleur correspondante dans la section `:root` du CSS en haut du fichier).
