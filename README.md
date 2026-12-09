# Atelier DOPAMIn — du Nenuscanner au modèle 3D dans Meshroom

[![Journées du Consortium 3D pour les Humanités Numériques 2026](docs/images/jc3dhn2026.jpg)](https://jc3dhn2026.sciencesconf.org/)

**Atelier 2 – Meshroom / DOPAMIn**, mardi 1er décembre 2026, 14 h – 17 h, musée Henri Prades (Lattes) —
[Journées du Consortium 3D pour les Humanités Numériques 2026](https://jc3dhn2026.sciencesconf.org/).

Animé par [Baptiste Brument](https://bbrument.github.io), [Nino Rottier](https://www.linkedin.com/in/nino-rottier/),
[Antoine Laurent](https://cv.hal.science/antoine-laurent-archeologie) et [Jean-Denis Durou](https://cv.hal.science/jean-denis-durou).

Vous allez **installer** Meshroom et ses plugins, puis **reconstruire** en 3D un objet photographié par le
Nenuscanner sous plusieurs éclairages.

> [!IMPORTANT]
> Faites les étapes 1 à 3 **avant l'atelier** : elles téléchargent 30 Go et durent 1 à 2 heures.

## Ce qu'il vous faut

| | |
| :-- | :-- |
| Système | Windows 10 ou 11, ou Linux (Ubuntu 22.04 ou plus récent) |
| Carte graphique | NVIDIA, pilote à jour (série RTX 30 ou plus récente pour LINO-UniPS) |
| Disque | 40 Go libres |
| Windows seulement | [Git pour Windows](https://git-scm.com/download/win), installé avec les options par défaut |

Sous Windows, LED-getter (`mrLedGetter`) ne s'installe pas : JAX n'y a pas de version GPU. Utilisez les templates
LINO-UniPS. Windows est en cours de test : dites-nous ce qui coince.

## 1. Télécharger ce dépôt

1. Bouton vert **Code**, puis **Download ZIP**.
2. Extrayez le zip dans un dossier au nom court, sans espace ni accent :
   - Windows : `C:\meshroom_3dhn`
   - Linux : `~/meshroom_3dhn`

## 2. Installer Meshroom

| Windows | Linux |
| :-- | :-- |
| Double-cliquez sur **`installer.bat`**. Il crée aussi un raccourci **Meshroom 3DHN** sur le Bureau. | Ouvrez un terminal dans le dossier, puis tapez `./installer.sh` |
| Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires**, puis **Exécuter quand même**. | |

Attendez le message **Meshroom est installé**. En cas de coupure, relancez.

<details>
<summary>Ou à la main, pour comprendre ce que fait le script</summary>

1. Ouvrez la page [Meshroom nightly](https://github.com/alicevision/Meshroom/releases/tag/nightly) et téléchargez
   `Meshroom-…-windows-full.zip` (Windows) ou `Meshroom-…-linux-full.tar.gz` (Linux).
2. Extrayez l'archive dans le dossier de ce dépôt, puis renommez le dossier obtenu en `Meshroom`.

Vous devez obtenir :

```text
meshroom_3dhn/
├── Meshroom/
│   └── Meshroom.exe  (ou Meshroom sous Linux)
├── installer.bat, convertir.bat, meshroom.bat …
└── templates/
```

</details>

## 3. Installer les plugins dans Meshroom

Les méthodes de l'atelier sont des **plugins**, que Meshroom installe lui-même.

1. Lancez Meshroom. Windows : double-cliquez sur **`meshroom.bat`**, ou sur le raccourci **Meshroom 3DHN** du Bureau.
   Linux : `./meshroom.sh`.
2. Cliquez sur **New Empty Project**, puis sur le bouton **Manage Plugins**, en haut à droite.

   ![Bouton Manage Plugins](docs/images/ui_manage_plugins.png)

3. Pour chaque plugin du tableau : cliquez sur sa ligne, puis sur **Install**, et attendez la mention `done`.
   Le pas-à-pas en images est dans [docs/plugins.md](docs/plugins.md).

   ![Installation d'un plugin](docs/images/ui_plugin_running.png)

   | Plugin | Rôle |
   | :-- | :-- |
   | `mrSegmentation` | détourer l'objet (SAM 3) |
   | `mrLedGetter` (Linux seulement) | stéréophotométrie calibrée |
   | `mrLINOUniPS` | stéréophotométrie par apprentissage |
   | `mrRNbNeuS2` | reconstruction 3D à partir des normales |
   | `mrEngravingSeg` (facultatif) | repérer les gravures sur les cartes de normales |

4. Cliquez sur **Restart Now** dans le bandeau bleu pour redémarrer Meshroom.
5. Fermez Meshroom, puis double-cliquez sur **`finaliser.bat`** (Windows) ou tapez `./finaliser.sh` (Linux) : il vérifie les plugins et
   télécharge le moteur de RNb-NeuS2. Attendez le message **Tout est prêt**.

<details>
<summary>Plan B : tout installer d'un coup, sans passer par l'interface</summary>

Double-cliquez sur `fast_install.bat` (Windows) ou lancez `./fast_install.sh` (Linux). Le script installe Meshroom,
les plugins requis et le moteur RNb-NeuS2 : il remplace les étapes 2 et 3. Ajoutez `--engraving` pour le
plugin facultatif `mrEngravingSeg` (environ 4,5 Go de plus). Quand **Installation terminée** s'affiche, passez à
l'étape 4.

</details>

## 4. Reconstruire l'objet

**Préparer les photos.** Le Nenuscanner fournit une archive `.zip`. En attendant un export direct pour Meshroom,
glissez-la sur **`convertir.bat`** (Linux : `./convertir.sh chemin/vers/archive.zip`).
Un dossier `…_meshroom` apparaît à côté de l'archive.

<details>
<summary>Contenu du dossier</summary>

```text
archive_meshroom/
└── PS/
    ├── PS_01/                      un dossier par position de l'objet
    │   ├── PS_01_led_01.nef … PS_01_led_12.nef     une photo par LED
    │   └── PS_01_ambient_all_leds.nef              toutes les LED allumées
    └── PS_02/ …
```

</details>

**Dans Meshroom :**

1. Lancez Meshroom. Windows : double-cliquez sur **`meshroom.bat`**, ou sur le raccourci **Meshroom 3DHN** du Bureau.
   Linux : `./meshroom.sh`.
2. **File > Open Template**, puis choisissez un fichier du dossier `templates/`. Le template du Nenuscanner
   existe en deux variantes, selon la méthode de stéréophotométrie :
   - `nenuscan_led_getter.mgt` : stéréophotométrie calibrée (LED-getter, Linux seulement) ;
   - `nenuscan_lino_unips.mgt` : stéréophotométrie par apprentissage (LINO-UniPS).

   Les deux détectent l'objet (SAM 3) et les marqueurs AprilTag 16h5 posés sur le plateau, et calculent les
   positions de l'appareil sur les photos « toutes LED ».

   Deux autres templates, pour aller plus loin :
   - `nenuscan_mv_led_getter.mgt` : si vous avez aussi des photos classiques de l'objet (dossier `MV/` à côté de
     `PS/`), elles servent à calculer les positions de l'appareil et le mesh d'initialisation ;
   - `nenuscan_lino_unips_engraving.mgt` : ajoute la détection de gravures (`mrEngravingSeg`).
   - `nenuscan_led_getter_twosides.mgt` : pour un objet photographié sur ses deux faces, retourné sur le plateau
     entre les deux séries. Chaque face a son `CameraInit` et ses positions de l'appareil ; les deux faces sont
     ensuite recalées avec les seuls points de l'objet (les marqueurs, eux, ne bougent pas avec lui), puis
     reconstruites ensemble. Les dossiers de pose des deux faces doivent porter des numéros différents (par
     exemple `PS_01` à `PS_12`, puis `PS_13` à `PS_24`). Ce template est réglé pour la pleine résolution
     (stéréophotométrie sans réduction, mesh RNb-NeuS2 à 1024, 25 000 itérations) et pour un os (prompt SAM 3
     `bone`) : adaptez le prompt à votre objet.

   Dans le graphe, chaque couleur est une partie du calcul : gris pour l'entrée et les masques, bleu pour les
   positions de l'appareil, prune pour le mesh d'initialisation (LED-getter seulement), vert pour la
   stéréophotométrie, ocre pour la reconstruction RNb-NeuS2 et la texture ; brique pour le recalage des deux faces
   (template deux faces).
3. Glissez le dossier `…_meshroom` dans la galerie d'images, à gauche.
4. **Étape à ne pas oublier.** Cliquez sur le nœud **ImageSegmentationSam3** et écrivez dans **Prompt** ce
   qu'est l'objet, en anglais (`statue`, `vase`, `stone`…). La valeur par défaut est `statue`. Si le mot ne
   décrit pas l'objet, celui-ci n'est pas détecté : le calcul continue sans message d'erreur, mais les caméras
   ne sont pas retrouvées et le résultat est vide.
5. **File > Save As**, dans un nouveau dossier.
6. Cliquez sur **Start**.

Le modèle 3D texturé s'affiche dans la vue 3D à la fin du calcul.

## En cas de problème

| Problème | Solution |
| :-- | :-- |
| L'installation s'arrête | Relancez `installer.bat` ou `./installer.sh` |
| « Plugins manquants » | Installez-les dans Meshroom (étape 3), puis relancez `finaliser` |
| LINO-UniPS : `expected scalar type Half but found BFloat16` | Carte graphique trop ancienne : utilisez le template LED-getter |
| « Meshroom n'est pas encore installé » | Faites l'étape 2 |
| « Le dossier de sortie existe déjà » | Supprimez l'ancien dossier `…_meshroom`, ou renommez-le |
| Windows : « UV command failed » à l'installation d'un plugin (`Filename too long` dans la fenêtre noire) | Lancez Meshroom par `meshroom.bat` (pas par `Meshroom.exe`), puis réinstallez le plugin. Si l'erreur reste : `git config --global core.longpaths true` dans un terminal, puis réessayez |
| Windows : « Failed to move the plugin » | Fermez les fenêtres de l'Explorateur ouvertes dans `Meshroom\plugins`, supprimez-y les dossiers commençant par `__` s'il y en a, puis réessayez. Si l'erreur reste, mettez en pause l'antivirus le temps de l'installation |
| Linux : « 3D Viewer unavailable » | Le calcul n'est pas touché. Ouvrez `MeshroomCache/Texturing/…/texturedMesh.obj` (à côté de votre projet) dans [MeshLab](https://www.meshlab.net). Sous Ubuntu 24.04, `sudo apt install libassimp5 libdraco8` rétablit la vue 3D |

## Pour aller plus loin

- Bannière : affiche des [JC3DHN 2026](https://jc3dhn2026.sciencesconf.org/), © Consortium 3DHN
- Méthodes et jeux de données : [mvml-heritage-meshroom](https://github.com/bbrument/mvml-heritage-meshroom)
- [Meshroom](https://github.com/alicevision/Meshroom) et ses plugins : [MeshroomHub](https://github.com/meshroomHub)

## Remerciements

Cet atelier s'appuie sur [**DOPAMIn**](https://www.cnrsinnovation.com/actualite/une-seconde-promotion-pour-le-programme-open-7-nouveaux-logiciels-scientifiques-a-valoriser/)
(*Diffusion Open de Photogrammétrie par AliceVision/Meshroom pour l'Industrie*), projet de la promotion 2024 du
programme [**OPEN**](https://www.cnrsinnovation.com/open/) de [CNRS Innovation](https://www.cnrsinnovation.com/).
OPEN soutient la valorisation de logiciels scientifiques libres : développeurs dédiés, gouvernance, partenariats
industriels.

**Responsable scientifique :** [Jean-Denis Durou](https://cv.hal.science/jean-denis-durou), [IRIT](https://www.irit.fr/) (INP-Toulouse)<br>
**Co-responsable :** [Lilian Calvet](https://fr.linkedin.com/in/lilian-calvet-42b1a689), [Balgrist University Hospital](https://www.balgrist.ch/)
