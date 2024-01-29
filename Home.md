# Tutoriel d'assemblage de la carte `Fil_Pilote`
![alt text](https://github.com/Dackara/Fil_Pilote/raw/main/Image/Photo/IMG_3848.JPG)

> [!IMPORTANT]
> Le principe d'utilisation de la Carte Fil pilote, repose sur le fait d'utilisé un __Microcontrôleur__ déjà présent dans votre local/armoire/tableau électrique, en d'autres mots, là où converge tous les les fil pilotes de vos chauffages.
> 
> Dans le code proposé, j'utilise un [ESP32 S3](https://amzn.to/3RCapBQ) qui déjà présent dans mon local technique (sur la carte [![Static Badge](https://img.shields.io/badge/PvBrain-v2.0-black?style=social&logo=quasar)](https://github.com/SeByDocKy/pvbrain2) )
> 
> Je vous recommande donc l'utilisation d'un esp32. Toutefois, en adaptant le code, n'importe quel contrôleur compatible i2c peut être utilisé avec la carte.

## Matériel pour 1 carte
- [x] `1` [SX1509](https://amzn.to/3RsjCN2)
- [x] `8` [MOC3043M](https://amzn.to/3NEjiK0) (ou `2` par zone à contrôler)
- [x] `8` [Diode 1N4007](https://amzn.to/3RyhLXa) (ou `2` par zone à contrôler)
- [x] `8` [Transistor 2N2222A](https://amzn.to/3v42aXx) (ou `1` par zone à contrôler)
- [x] `8` [LED](https://amzn.to/3RyhLXa) 3mm (ou `2` par zone à contrôler)
- [x] `2` [Resistance](https://amzn.to/3GTGnEz) 4.7kΩ 1/4W
- [x] `8` [Resistance](https://amzn.to/3GTGnEz) 10kΩ 1/4W (ou `2` par zone à contrôler)
- [x] `16` [Resistance](https://amzn.to/3GTGnEz) 470kΩ 1/4W (ou `4` par zone à contrôler)
- [x] `4` [Resistance](https://amzn.to/3GRP8iG) 10kΩ 1W ou 1/2W (ou `1` par zone à contrôler)
- [x] `1` [Connecteur JST XH](https://amzn.to/3TBzzmA) 2pin
- [x] `1` [Connecteur JST XH](https://amzn.to/3TBzzmA) 4pin
- [x] `2` [Connecteur JST XH](https://amzn.to/3TBzzmA) 6pin
- [x] `~` [Pin Header](https://amzn.to/3TwQVkJ) 2x9pin et 2x6pin
- [x] `3` [Bornier](https://amzn.to/41xVoWk) 2pin
- [x] `2` [Porte fusible](https://amzn.to/41xVoWk) (ou `1` si une seul phase en entée)
- [x] `2` [Fusible verre](https://amzn.to/3TExkPw) (ou `1` si une seul phase en entée)
### Pour option Linky/Téléinfo
- [x] `1` [Optocoupleurs LTV-814](https://amzn.to/3vg71oU)
- [x] `1` [Connecteur JST XH](https://amzn.to/3TBzzmA) 2pin
- [x] `1` [Transistor BS170](https://amzn.to/3ve7A2r)
- [x] `2` [Resistance](https://amzn.to/3GTGnEz) 10kΩ 1/4W
- [x] `1` [Resistance](https://amzn.to/3GTGnEz) 1kΩ 1/4W
- [x] `1` [Bornier](https://amzn.to/41xVoWk) 2pin
### Optionnel pour fixation
- [x] `1` [Vis nylon](https://amzn.to/3NFw8b3) M3

## Outillage
- [x] `1` Fer à souder à pointe fine (si vous n'êtes pas équipé, je vous recommande l'excellent TS100)
- [x] `1` Bobine de fil d'étain (de préférence 0,5 mm)
- [x] `1` Pince coupante
- [x] `1` Troisième main (facultatif mais bien utile)
- [x] `1` Multimètre (pour vérifier les soudures)

## Schéma de principe
![alt text](https://github.com/Dackara/Fil_Pilote/blob/main/Image/Schematic.png)

## Circuit imprimé

### Face avant
![alt text](https://github.com/Dackara/Fil_Pilote/blob/main/Image/TopSide.png)

### Face arrière
![alt text](https://github.com/Dackara/Fil_Pilote/blob/main/Image/BottomSide.png)