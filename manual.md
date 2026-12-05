# ENGLISH MANUAL

## 1. Presentation

Pic Ungrid is an application for reconstructing an image divided into fragments. It allows you to:

- Load several fragments
- Automatically place them by comparing the colors at their edges
- Correct their layout manually
- Export the result as PNG or JPEG

All processing is performed entirely in the browser. Images are neither sent nor uploaded to a server.

## 2. Installation

Pic Ungrid consists of a single local file: `pic-ungrid.html`.

1. Place the `pic-ungrid.html` file in a folder.
2. Open the file in a recent browser.

No installation, local server, or additional configuration is required.

## 3. Main Usage

Use this quick procedure to quickly reconstruct and export an image.

1. Open Pic Ungrid.
2. In **Load Fragments**, click the drop zone or **Load Images**.
3. Select several image files.
4. Wait for the fragments to load. The grid is created automatically.
5. Check the preview. If necessary, exchange fragment positions:
   - On a computer: drag one fragment onto another.
   - On a touch screen: tap one fragment, then tap the fragment with which you want to exchange it.
6. Click **Auto Arrange** to try a new layout.
7. In **Export**, choose PNG or JPEG.
8. Optionally enter a filename.
9. Click **Validate and Save**.

For the best results, use fragments from the same image, with the same dimensions or at least the same width-to-height ratio.

## 4. Detailed Usage

### General Interface

The application contains three sections:

1. **Load Fragments**: image loading
2. **Grid**: configuration of rows and columns
3. **Export**: format, quality, and filename selection

The central preview shows the fragments in their current positions.

At the top of the page, the **FR** and **EN** buttons switch the interface language.

### Loading Fragments

You can load images in several ways:

- Click the drop zone and select multiple files.
- Click **Load Images**.
- Drag files from your computer and drop them into the drop zone.

Files whose MIME type is not an image are ignored.

Loading a new set of images replaces the previously loaded fragments.

After loading, the application checks the width-to-height ratios. If the fragments differ, it displays a warning: the automatic result may be distorted or less accurate.

If no valid image file is found, the application displays an error message.

### Configuring the Grid

After loading, Pic Ungrid automatically estimates a grid close to a square.

To choose a grid:

1. Enter the number of rows.
2. Enter the number of columns.
3. Click **Apply Grid**.

The number of rows multiplied by the number of columns must exactly match the number of loaded fragments.

Examples:

- 12 fragments: 3 rows × 4 columns
- 9 fragments: 3 rows × 3 columns
- 6 fragments: 2 rows × 3 columns

If the values are invalid or their product does not match the number of fragments, the grid is not changed.

### Automatic Arrangement

The **Auto Arrange** button places fragments by analyzing edge similarity:

- The right edge of a fragment is compared with the left edge of the next fragment.
- The bottom edge of a fragment is compared with the top edge of the fragment below it.

The application tries several starting points and keeps the layout with the lowest color differences.

This algorithm is a fast estimate. It does not guarantee an exact reconstruction of the original image, especially for repetitive patterns or uniform areas.

### Manual Movement

Each fragment displays a number indicating its position in the grid.

#### On a Computer

Drag a fragment with the mouse and drop it onto another fragment. The two fragments exchange positions.

#### On a Touch Screen

1. Tap a fragment to select it.
2. Tap another fragment to exchange their positions.

The selected fragment is highlighted. Tap it again to cancel the selection.

### Exporting an Image

#### Format

In **Format**, choose:

- **PNG (lossless)**: preserves the image data without lossy compression
- **JPEG (compressed)**: produces a more compact image

For JPEG, a **JPEG Quality** slider adjusts the quality from 10% to 100%. The default value is 92%.

- Lower quality generally reduces file size.
- Higher quality preserves more detail.

#### Filename

In **Filename**, enter a name without an extension.

Example:

```text
reconstructed_photo
```

If the field is empty, `collage` is used.

A timestamp is automatically added to prevent files from being overwritten:

- PNG: `reconstructed_photo_1733513600000.png`
- JPEG: `reconstructed_photo_1733513600000.jpg`

#### Saving

Click **Validate and Save** to assemble the fragments in a browser canvas and download the result.

The export button is available as soon as at least one valid fragment has been loaded.

### Output Dimensions

The output uses the width and height of the first loaded fragment as the dimensions of each grid cell.

For a grid with `r` rows and `c` columns:

- Final width: width of the first fragment × c
- Final height: height of the first fragment × r

Fragments with different dimensions may be resized. Use fragments of the same size for greater accuracy.

### Mobile Usage

On a screen narrower than 768 pixels:

1. Tap **Menu** to open the controls.
2. Load the fragments and configure the grid.
3. Tap the left arrow, the dark overlay, or press Escape to close the menu.
4. Rearrange the fragments in the preview.
5. Reopen **Menu** to access export.

### Status Messages

Each section displays messages indicating its state:

- Green: operation successful
- Red: error or warning
- Neutral: operation in progress or information

Examples:

- `image(s) loaded`
- `Grid applied`
- `Automatic arrangement completed`
- `Image saved successfully`

### Limitations

- Automatic arrangement relies only on the similarity of pixels along fragment edges.
- It cannot precisely determine the orientation of repetitive patterns.
- Fragments with different dimensions or proportions may reduce accuracy.
- Several manual exchanges may be necessary.
- Fragments, settings, and positions are not saved after closing or refreshing the page.

## 5. Compatibility

Use a recent browser that supports:

- Local image files
- Drag and drop
- Object URLs
- HTML canvases
- File generation and download with `canvas.toBlob()`

Language selection is available in every display mode.

# MANUEL FRANCAIS

## 1. Présentation

Pic Ungrid est une application de reconstitution d'images découpées en fragments. Elle permet de :

- Charger plusieurs fragments ;
- Les placer automatiquement en comparant les couleurs de leurs bords ;
- Corriger leur disposition manuellement ;
- Exporter le résultat en PNG ou en JPEG.

Le traitement est effectué entièrement dans le navigateur. Les images ne sont ni envoyées ni téléversées vers un serveur.

## 2. Installation

Pic Ungrid est composé d'un seul fichier local : `pic-ungrid.html`.

1. Placez le fichier `pic-ungrid.html` dans un dossier.
2. Ouvrez ce fichier dans un navigateur récent.

Aucune installation, aucun serveur local et aucune configuration supplémentaire ne sont nécessaires.

## 3. Usage principal

Cette procédure permet de reconstituer et d'exporter rapidement une image.

1. Ouvrez Pic Ungrid.
2. Dans **Charger les fragments**, cliquez sur la zone de dépôt ou sur **Charger les images**.
3. Sélectionnez plusieurs fichiers image.
4. Attendez que les fragments soient chargés. La grille est créée automatiquement.
5. Vérifiez l'aperçu. Si nécessaire, échangez les positions des fragments :
   - Sur ordinateur : glissez un fragment sur un autre.
   - Sur écran tactile : touchez un fragment, puis touchez celui avec lequel vous souhaitez l'échanger.
6. Cliquez sur **Ré-arrangement automatique** pour tenter une nouvelle disposition.
7. Dans **Export**, choisissez PNG ou JPEG.
8. Saisissez éventuellement un nom de fichier.
9. Cliquez sur **Valider et enregistrer**.

Pour de meilleurs résultats, utilisez des fragments provenant de la même image, ayant la même taille ou au moins le même rapport largeur/hauteur.

## 4. Usage détaillé

### Interface générale

L'application comprend trois sections :

1. **Charger les fragments** : chargement des images ;
2. **Grille** : configuration des lignes et des colonnes ;
3. **Export** : choix du format, de la qualité et du nom du fichier.

L'aperçu central présente les fragments dans leur position actuelle.

En haut de la page, les boutons **FR** et **EN** permettent de changer la langue de l'interface.

### Charger les fragments

Vous pouvez charger les images de plusieurs manières :

- Cliquez sur la zone de dépôt puis sélectionnez plusieurs fichiers.
- Cliquez sur le bouton **Charger les images**.
- Faites glisser les fichiers depuis votre ordinateur et déposez-les dans la zone de dépôt.

Les fichiers dont le type n'est pas une image sont ignorés.

Le chargement d'un nouveau jeu d'images remplace les fragments précédemment chargés.

Après le chargement, l'application vérifie les rapports largeur/hauteur. Si les fragments sont différents, elle affiche un avertissement : le résultat automatique peut être déformé ou moins précis.

Si aucun fichier image valide n'est trouvé, l'application affiche un message d'erreur.

### Configurer la grille

Après le chargement, Pic Ungrid estime automatiquement une grille proche d'un carré.

Pour choisir une grille :

1. Saisissez le nombre de lignes.
2. Saisissez le nombre de colonnes.
3. Cliquez sur **Appliquer la grille**.

Le produit des lignes par les colonnes doit être exactement égal au nombre de fragments chargés.

Exemples :

- 12 fragments : 3 lignes × 4 colonnes ;
- 9 fragments : 3 lignes × 3 colonnes ;
- 6 fragments : 2 lignes × 3 colonnes.

Si les valeurs ne sont pas valides ou si leur produit ne correspond pas au nombre de fragments, la grille n'est pas modifiée.

### Réarrangement automatique

Le bouton **Ré-arrangement automatique** place les fragments en analysant la ressemblance entre leurs bords :

- Le bord droit d'un fragment est comparé au bord gauche du fragment suivant.
- Le bord inférieur d'un fragment est comparé au bord supérieur du fragment situé en dessous.

L'application essaie plusieurs points de départ et conserve l'agencement présentant les différences de couleurs les plus faibles.

L'algorithme est une estimation rapide. Il ne garantit pas la reconstruction exacte de l'image originale, notamment pour les motifs répétitifs ou les zones uniformes.

### Déplacement manuel

Chaque fragment affiche un numéro indiquant sa position dans la grille.

#### Sur ordinateur

Glissez un fragment avec la souris et déposez-le sur un autre fragment. Les deux fragments échangent leur position.

#### Sur écran tactile

1. Touchez un fragment pour le sélectionner.
2. Touchez un autre fragment pour échanger leur position.

Le fragment sélectionné est mis en évidence. Touchez-le une nouvelle fois pour annuler la sélection.

### Exporter une image

#### Format

Dans **Format**, choisissez :

- **PNG (sans perte)** : conserve les données de l'image sans compression avec perte ;
- **JPEG (compressé)** : produit une image plus compacte.

Pour JPEG, un curseur **Qualité JPEG** permet de régler la qualité entre 10 % et 100 %. La valeur par défaut est 92 %.

- Une qualité faible réduit généralement la taille du fichier.
- Une qualité élevée conserve davantage de détails.

#### Nom du fichier

Dans **Nom du fichier**, saisissez un nom sans extension.

Exemple :

```text
photo_reconstituee
```

Si le champ est vide, le nom `collage` est utilisé.

Un horodatage est ajouté automatiquement afin d'éviter l'écrasement des fichiers :

- PNG : `photo_reconstituee_1733513600000.png`
- JPEG : `photo_reconstituee_1733513600000.jpg`

#### Enregistrement

Cliquez sur **Valider et enregistrer** pour assembler les fragments dans un canevas du navigateur et télécharger le résultat.

Le bouton d'export est disponible dès qu'au moins un fragment valide a été chargé.

### Dimensions du résultat

Le résultat utilise la largeur et la hauteur du premier fragment chargé comme dimensions de chaque cellule.

Pour une grille de \(r\) lignes et \(c\) colonnes :

- Largeur finale : largeur du premier fragment × c ;
- Hauteur finale : hauteur du premier fragment × r.

Les fragments ayant une taille différente peuvent être redimensionnés. Pour une meilleure précision, utilisez des fragments de même taille.

### Utilisation sur mobile

Sur un écran de moins de 768 pixels :

1. Touchez **Menu** pour ouvrir les commandes.
2. Chargez les fragments et configurez la grille.
3. Touchez la flèche gauche, appuyez sur l'arrière-plan sombre ou utilisez la touche Échap pour fermer le menu.
4. Réorganisez les fragments dans l'aperçu.
5. Rouvrez **Menu** pour accéder à l'export.

### Messages de statut

Chaque section affiche des messages indiquant son état :

- Vert : opération réussie ;
- Rouge : erreur ou avertissement ;
- Couleur neutre : opération en cours ou information.

Exemples :

- `image(s) chargée(s)` ;
- `Grille appliquée` ;
- `Ré-arrangement automatique effectué` ;
- `Image enregistrée avec succès`.

### Limites

- Le réarrangement automatique repose uniquement sur la ressemblance des pixels situés sur les bords.
- Il ne peut pas déterminer précisément le sens des motifs répétitifs.
- Les fragments de dimensions ou de proportions différentes peuvent réduire la précision.
- Plusieurs échanges manuels peuvent être nécessaires.
- Les fragments, paramètres et positions ne sont pas enregistrés après la fermeture ou le rechargement de la page.

## 5. Compatibilité

Utilisez un navigateur récent prenant en charge :

- Les fichiers image locaux ;
- Le glisser-déposer ;
- Les objets URL ;
- Les canevas HTML (`canvas`) ;
- La génération et le téléchargement de fichiers avec `canvas.toBlob()`.

Le changement de langue est disponible dans tous les modes d'affichage.
