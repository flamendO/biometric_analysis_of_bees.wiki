# Installation

> [!WARNING]
> **→ Le logiciel n'est disponible que sur WINDOWS !**

**Étape 1** → Vous devez ouvrir le fichier *Installateur* qui se trouve dans */src/Black Bees Installer*
**Étape 2** → Suivez les indications de l'*installateur* pour finaliser l'installation

# Documentation Code

> [!TIP]
> Un fichier *src/dist/gui/installateur_module.ps1* vous permet d'installer directement tous les packages *python* nécessaires pour executer tous les codes. Pour lancer ce script, ouvrez un **powershell**, et lancer directement la commande : 

```powershell
.\installateur_module.ps1
```

## Extraction des Ailes (**Wing Extraction**)

> [!NOTE]
> wing_extraction.py


La fonction *wing_extraction* prends en paramètre une image avec les ailes d'abeilles et renvoie le nombre d'image d'aile
d'abeilles extraites, elle enregistre également les images extraites sous le nom "idx.png" avec idx un entier allant de
1 au Nombre total d'images détectées.

• Prototype :
**wing_extraction** : *[filename] -> [number_of_extracted_images]*

```python
def wing_extraction(filename): # Avec l'extension
    
    nom_fichier = filename 

    image = skio.imread(nom_fichier)
    size = image[:,:,0].shape

    image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

    # Pour obtenir les meilleurs résultats sur le seuillage on commence par flouter l'image pour diminuer le bruit autrement,
    # le seuillage considérerait les moindres points foncés issus du bruit sur les zones claires et inversement. C'est 
    # le bruit sel & poivre que l'on veut réduire.


    image = skio.imread(nom_fichier)
    image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

    med = cv2.medianBlur(image,15)
    haus = cv2.bilateralFilter(med, 20, 50, 50) # Blurry the image 
    
    # Le seuillage donnant les meilleurs résultats est le seuillage d'Otsu, on l'effectue alors.

    seu, th = cv2.threshold(haus,0,255,cv2.THRESH_BINARY+cv2.THRESH_OTSU)


    # Ensuite, on veut uniquement les rectangles donc on réalise un opening pour supprimer les artefacts sur l'image.
    # On le fait deux fois, pour supprimer le plus d'artefacts possible.

    th2 = th.copy()
    kernel = cv2.getStructuringElement(cv2.MORPH_RECT,(17,17))
    opening = cv2.morphologyEx(th2, cv2.MORPH_CLOSE, kernel)

    opening2 = cv2.morphologyEx(opening, cv2.MORPH_CLOSE, kernel) # Il est écrit "close" car cela dépend si l'image est 
    # blanche sur fond noir ou noir sur fond blanche mais l'opération est la même. 

    # L'opération d'opening réduit l'épaisseur des bords des rectangles donc on va les élargir avec une 


    kernel = cv2.getStructuringElement(cv2.MORPH_RECT,(10,10))
    final2 = cv2.erode(opening2,kernel,iterations = 4)
    final3 = cv2.dilate(final2,kernel,iterations = 4)
    
    # A partir de la on va commencer la détection des rectangles, on ouvre l'image initiale pour ensuite 
    # découper les rectangles par dessus.
    image = skio.imread(nom_fichier)

    # A l'aide d'openCV on détecte automatiquement les positions des contours. contours est une liste
    contours =cv2.findContours(final3,cv2.RETR_EXTERNAL,cv2.CHAIN_APPROX_NONE)[0]

    # Ensuite on boucle sur les contours puis on stock ceux étant des rectangles dans la liste cntrRect.
    cntrRect = []
    idx = 0
    print(os.getcwd())
    # verification pour le stockage des fichiers
    if os.path.isdir("./save"):
        shutil.rmtree("./save")
        print("Fichier supprimé")

    os.mkdir("./save")
    os.chdir("./save")

    for i in contours:
            epsilon = 0.05*cv2.arcLength(i,True) # Cette fonction calcul le périmètre du contour i, puisque l'on veut 
            # un contour fermé, on ajoute le paramètre True.
            # Then this perimeter is used to calculate the epsilon value for cv2.approxPolyDP() function with a 
            # precision factor for approximating the rectangle.
        
            approx = cv2.approxPolyDP(i,epsilon,True) # Le périmetre précédemment calculé permet alors d'estimer
            # le rectangle le plus proche de ce dernier
            if len(approx) == 4: # on vérifie que le polygone à 4 cotés 
                cv2.drawContours(image,cntrRect,-1,(0,255,0),2)
                cntrRect.append(approx)
                x, y, w, h = cv2.boundingRect(i)
                if w > 400 or h > 600 or w < 100 or h < 100 : # On connait les tailles approximatives de chaque rectangle
                    # donc on supprime ceux trop éloignés. 
                    continue
                roi = image[y:y + h, x:x + w]
                idx += 1
                cv2.imwrite(str(os.getcwd()) + '/' + str(idx) + '.png', roi)
                
    os.chdir("../")            
    return idx
```

> [!NOTE]
> extract_file_paths.py

La fonction *extract_file_paths* permet d'extraire les chemins de tous les fichiers dans un répertoire avec leur chemin complet.

```python
def extract_file_paths(directory):
    # Liste les fichiers dans le répertoire
    files = os.listdir(directory)
    
    # Extrait le chemin entier
    file_paths = [os.path.join(directory, file) for file in files if file != '.DS_Store' and os.path.isfile(os.path.join(directory, file))]
    
    return file_paths
```


## Rotation des Ailes (Rotate Wing)

> [!NOTE]
> rotate_wing.py

*rotate_wing* est un module permettant de retourner une image d'aile en fonction de
la plus grosse nervure de l'aile.

• Étapes : 

1- Seuillage pour ne récupérer que la grosse nervure

2- Binarisation

3- Récupération des lignes avec HoughLines

4- Calcul des angles par rapport à la verticale (on obtient une liste d'angles)

5- Prendre l'angle median 

6- Tourner l'image par rapport à cet angle

• Prototype :
**rotate_wing** : *[image] -> [image_tourne, angle (degré)]*


```python
def rotate_wing(img_path):
    
    ## ÉTAPE 1
    image = sk.imread(img_path)
    shape = image.shape
    
    
    if len(shape) == 2:  # On vérifie si l'image est en niveaux de gris
        image_gray = image
    else:
        image_gray = skc.rgb2gray(image)  
    
    A = np.zeros(shape)
    
    o = skf.threshold_otsu(image_gray) # Seuillage
    o = o/1.5
    image_gray[image_gray < o] = 0
    image_gray[image_gray > o] = 1

    
    rectan = morpho.rectangle(10, 3)
    image_ouv = morpho.binary_closing(image_gray, rectan)
    image_f = morpho.binary_opening(image_ouv, rectan)
    image_ero = morpho.binary_dilation(image_f, morpho.square(5))
    image_ero = morpho.binary_dilation(image_f, morpho.rectangle(13, 3))

    ## ÉTAPE 2
    seuil = 0.5  
    image_binaire = (image_ero > seuil).astype(np.uint8)

    ## ÉTAPE 3
    
    lines = cv2.HoughLinesP(image_binaire, 1, np.pi / 180, threshold=100, minLineLength=100, maxLineGap=10)
    
    if lines is not None:
        
        for line in lines:
            x1, y1, x2, y2 = line[0]
            cv2.line(image_binaire, (x1, y1), (x2, y2), (255, 255, 255), 1)

        ## ÉTAPE 4
        angles = []
        for line in lines:
            x1, y1, x2, y2 = line[0]
            angle = np.arctan2(y2 - y1, x2 - x1) * 180 / np.pi
            angles.append(angle)
        
        ## ÉTAPE 5
        ang = np.abs(np.median(angles))
    

        ## ÉTAPE 6
        image_rot = rotate(image, -(90-ang), resize=False, center=None, order=None,
                           mode='constant', cval=1)

        return image_rot, ang
    else:
        return image, 0
```


## Détection des points (Point Detector)

> [!NOTE]
> cornerharris.py

*cornerharris.py* est un module qui permet de détecter les intersections à l'aide de la fonction **cornerHarris** de OpenCV.
    
L'image en entrée est en binaire (0, 1). Elle est pré-filtré avant son entrée dans cornerHarris par la fonction filtrage (nettoyage et affinage). 
    
• Étapes :

1- Détéction des intersections grâce à cornerHarris (paramètres : image / taille du voisinage / paramètre d'ouverture du filtre de Sobel / paramètre libre de l'équation de détéction de Harris. Cette étape renvoie une image dont chaque pixel a une valeur élevée si forte probabilité que ce soit une intersection, faible valeur si faible probabilité d'intersection.
    
2- Seuillage de cette nouvelle image pour ne garder que les points qui sont des intersections.
    
3- Transformation des groupes de points en un point singulier en chaque intersection.
    
4- Récupération des coordonnées des points d'intersection.

• Prototype :
**cornerharris** : *[image, paramètre, threshold] -> [liste_coord]*

```python
def cornerharris (image, para1, threshold):
    
    image = np.float32(image)
        
    
    # Première étape
    points = cv2.cornerHarris(image, 5, 3, para1)  # para1 : mis à jour automatiquement par detection_automatique_cubital
    
    # Deuxième étape
    points_thresh = (points > threshold) * 1       # idem pour threshold
    points_thresh = sku.img_as_ubyte(points_thresh)
    
    # Troisième étape
    contours, _ = cv2.findContours(
        points_thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    
    # Boucle à travers les tâches blanches autour des intersections pour trouver le centre
    for i, c in enumerate(contours):
    
        # Obtention des frontières des tâches blanches
        x, y, w, h = cv2.boundingRect(c)
        # Calcul des centres des tâches blanches
        cx = int(x + 0.5 * w)
        cy = int(y + 0.5 * h)
    
        # Dessin d'un pixel au milieu détecté
        fillPosition = (cx, cy)
        fillColor = (0, 0, 0)
        cv2.floodFill(points_thresh, None, fillPosition, fillColor,
                      loDiff=(10, 10, 10), upDiff=(10, 10, 10))
        points_thresh[cy, cx] = 255
    
    # Quatrième étape
    liste_coord = []
    shape = np.shape(points_thresh)
    for i in range(shape[0]):
        for j in range(shape[1]):
            if points_thresh[i, j] == 255:
                liste_coord = liste_coord + [(i, j)]
                
    
    plt.figure()
    plt.imshow(image)
    global indice_images
    
    
    # Marquer les points sur l'image
    for coordonnees in liste_coord:
        plt.scatter(coordonnees[1], coordonnees[0], color='red', marker='o')
    plt.savefig('../tmp/'+str(indice_images)+'.png')
    indice_images = indice_images + 1
    plt.close()
    
        
    return (liste_coord)
```
