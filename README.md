# FitLog V3
Carnet personnel de musculation, pesées et repas, PWA sans compte.

## Publication GitHub Pages
1. Créer un dépôt `FitLog` sur GitHub.
2. Extraire cette archive et placer ses fichiers à la racine du dépôt (ne pas envoyer l’archive elle-même).
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
4. Ouvrir l’URL HTTPS affichée dans Pages dans Safari sur l’iPhone. Partager > Sur l’écran d’accueil.

## Utilisation
- Repas : sélectionner le jour, ajouter un aliment et sa quantité, ou dupliquer les repas d’une autre date.
- Recettes : sélectionner les ingrédients dans la bibliothèque (ajouter d’abord les aliments manquants), puis saisir leurs masses et le poids du plat final. Les valeurs sont calculées pour 100 g du plat final. Les anciens journaux ne sont pas recalculés après modification d’une recette.
- Code-barres : dans Ajouter un aliment, activer la caméra ou saisir le code manuellement. Internet est nécessaire. Le scanner charge ZXing Browser 0.1.5 depuis jsDelivr et la recherche interroge Open Food Facts. Vérifier les valeurs sur l’emballage. La caméra requiert HTTPS et une autorisation Safari.
- Apple Santé : sur iPhone, ouvrir Santé > profil > Exporter toutes les données de santé. Extraire le ZIP dans Fichiers, puis choisir export.xml dans Réglages > Importer les pesées Apple Santé. Seules les pesées sont importées, les dates existantes restent intactes. L’import reste local. Pas de synchronisation HealthKit automatique dans une PWA.
- Sauvegarde : exporter le JSON depuis Réglages avant tout changement d’adresse ou de téléphone. Les anciennes données FitLog du même domaine sont conservées. Les fichiers publics ne contiennent aucune pesée personnelle.

## Sources externes
- Open Food Facts : https://world.openfoodfacts.org/ (données sous ODbL ; vérifier les valeurs nutritionnelles).
- ZXing Browser : https://github.com/zxing-js/browser (scanner, licence MIT).
- Les repas et pesées sont stockés localement. Les codes-barres recherchés sont transmis à Open Food Facts. Les données nutritionnelles sont des estimations, sans objectif de déficit à compenser.
