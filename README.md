# Sens Lab — trouve ta sensibilité Apex

Aim trainer 3D dans le navigateur pour trouver sa sensibilité de souris dans Apex Legends.

- Tracking d'un mannequin qui strafe (ADAD, sauts), puis flicks sur des mannequins qui apparaissent.
- Cinq sensibilités testées à l'aveugle (A à E), dans un ordre aléatoire.
- Même formule qu'Apex : 0,022° par count × sensibilité, FOV Apex reproduit.
- Raw input dans Chrome et Edge : la souris est lue sans l'accélération Windows.
- À la fin : la sensibilité conseillée, la courbe de score, le cm/360, l'eDPI et un diagnostic (retard en tracking, overshoot, tremblement).

## Utilisation

1. Ouvre la page dans Chrome ou Edge, sur PC.
2. Entre tes DPI, ta sensibilité Apex actuelle et ton FOV (Paramètres → Vidéo → Champ de vision).
3. Recommandé : « Calibrer avec une règle » (30 secondes).
4. Lance le test en mode Précis (environ 6 minutes). Échap met en pause.

Conseil : si ta souris est en 4000 ou 8000 Hz, passe-la en 1000 Hz le temps du test. Les navigateurs saccadent avec les polling rates très élevés, et ça ne change rien à la sensibilité.

## Mettre en ligne avec GitHub Pages

1. Crée un dépôt public et envoie `index.html` à la racine (Add file → Upload files).
2. Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Après une minute, la page est en ligne sur `https://<ton-pseudo>.github.io/<nom-du-depot>/`.
