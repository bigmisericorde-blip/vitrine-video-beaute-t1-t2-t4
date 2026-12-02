# Gabarits beauté T1, T2 et T4

Cette livraison contient uniquement les gabarits Web T1, T2 et T4, sans gabarit T3. Les moteurs, formulaires, ressources et crédits proviennent de la version publique `d9388d2045b31216f3c69664e1636ff5cd94d9ab` du dépôt [vitrine-video-gabarits-t1-t4](https://github.com/bigmisericorde-blip/vitrine-video-gabarits-t1-t4). T2 et T4 comprennent les mêmes quatre questions : nom, lieu et téléphone obligatoires ; prix de départ facultatif.

Dans chaque dossier `T1/images-scenes`, `T2/images-scenes` et `T4/images-scenes` : 12 images de scènes (4 par métier : coiffeur, coiffeuse, esthéticienne), ainsi que le texte retrouvé pour le numéro JSON correspondant. Les fichiers sont copiés du dossier Drive organisé, sans modification : images T1 présentes dans le dossier Drive et nouvelles images T2 et T4. **Ces images sont jointes comme références séparées : elles n'ont pas été intégrées dans les écrans ou le code des moteurs.** Leur correspondance exacte avec les consignes et durées actuelles reste à vérifier ; voir `PROVENANCE-IMAGES.txt`. En particulier, les textes historiques et le guide actuel T4 ne reprennent pas nécessairement les dernières consignes souhaitées pour les scènes.

## Utilisation des gabarits

Lancer un serveur Web à la racine : `python3 -m http.server 8000`, puis ouvrir :

- T1 : `/T1/index.html`
- T2 : `/T2/index.html`
- T4 : `/T4/coiffure-t4/index.html`

Un navigateur compatible avec WebCodecs et Web Locks est nécessaire. La rotation musicale commune fonctionne sur une même origine et un même profil, pas entre appareils. Lisez les README et les crédits de chaque gabarit avant utilisation ; ce n'est pas une intégration Android. Les cas de validation clients du Drive ne sont pas inclus dans cette version publique.
