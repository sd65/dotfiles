# Firefox — icônes de favoris et d'extensions en noir et blanc

`userChrome.css` passe en monochrome les favicons des favoris (barre, menus, side bar) et les icônes des extensions (barres d'outils, menu de débordement, panneau des extensions), ainsi que les onglets épinglés. Les icônes reprennent leur couleur d'origine au survol ou au focus clavier.

## Installation

1. Dans Firefox, ouvrir `about:config` et accepter l'avertissement.
2. Mettre la préférence `toolkit.legacyUserProfileCustomizations.stylesheets` à `true`.
3. Ouvrir `about:support` → **Dossier de profil** → **Ouvrir le dossier**.
4. Créer un dossier `chrome` dans ce dossier de profil, puis y copier `userChrome.css` :
   ```
   <profil>/chrome/userChrome.css
   ```
5. Quitter complètement Firefox et le relancer.

## Réglage

En haut de `userChrome.css`, `--bw-contrast` contrôle l'intensité du noir et blanc :

- `1.2` : rendu par défaut, monochrome propre
- `1.35` : plus marqué
- `40` avec `--bw-brightness: 1.1` : rendu noir et blanc pur (1 bit), certains favicons multicolores perdent des détails

Les changements sont pris en compte après un redémarrage complet de Firefox.
