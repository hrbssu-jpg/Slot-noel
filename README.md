# 🎄 Machine à Sous de Noël

Jeu de machine à sous en un seul fichier HTML, sans dépendance, thème Noël.

**Musique de fond personnalisée** : si un fichier `Money.mp3` (libre de droits) est présent
dans le dossier du jeu, il est joué en boucle ; sinon, repli automatique sur la version
synthétisée « Jingle Bells + grelots ». La configuration se fait dans l'objet `SONS`
en tête du script de `index.html`.

## Règles du jeu

- **3 essais** par partie.
  Sous-titre du jeu : « 3 essais » (la mention « cagnotte garantie de 1000 € » n'apparaît plus en en-tête).
- Chaque essai rapporte un gain aléatoire **multiple de 100 €** (0 €, 100 €, ..., 1000 €).
- **La somme des gains des 3 essais est toujours exactement 1000 €** : la répartition
  entre les essais est tirée au hasard (coupe aléatoire de la cagnotte), mais le total
  est garanti. Pendant la partie, seul le gain du tirage en cours est affiché ; le
  gain total et le détail des 3 essais sont révélés en fin de partie.
- Symboles : 🎅 gros gain • 🎄 beau gain • ⭐ bon gain • 🎁 moyen • 🔔 petit • ❄️ essai sans gain.

## Accès par QR code

1. Hébergez `index.html` en ligne (GitHub Pages, Netlify Drop, serveur interne, etc.).
2. Ouvrez `qr.html`, collez l'URL publique du jeu, cliquez **Générer le QR code**.
3. Imprimez / projetez le QR code : un flash avec le téléphone ouvre directement le jeu.

> La page `qr.html` utilise la bibliothèque qrcodejs via CDN : une connexion internet
> est nécessaire au moment de générer le QR (le jeu lui-même, lui, fonctionne hors ligne).

## Fichiers

| Fichier      | Rôle                                  |
|--------------|---------------------------------------|
| `index.html` | Le jeu (autonome, mobile-friendly)    |
| `qr.html`    | Générateur de QR code d'accès         |
