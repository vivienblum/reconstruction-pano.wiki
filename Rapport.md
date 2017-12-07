# Application
## Points corners
## Matches
## Panorama
# Limites
## FAST
Ma fonction fast récupère entre 80% et 95% de points corners corrects.
## Homographie
La matrice homographique que je récupère n'est pas correcte, j'utilise donc la fonction `findHomography()` d'OpenCv.
## Images multiple
Le programme est adapté pour construire une panorama en récupérant plusieurs images. Malheureusement la panorama construite est efficiente que dans le cas de 2 images du fait que je ne recalcule pas l'homography de l'image à ajouter avec la panorama existante mais avec la dernière image.