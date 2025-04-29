# 237 samples

## MAJ de Clément 16.04

Prototype fonctionnel :+1: 

- Arduino R4 Wifi se connecte a un réseau via son esp32-S3
- la librairie arduino AppleMidi permet de se connecter comme instrument midi via rtp/udp (Connexions Midi sous mac ou alors avec rtpMidi sur pc)
- Arduino envoie des notes midi ou des CC suivant un capteur trouvé dans un tiroir, le ADPS-9960 (i2c), range de détection de 5cm à 30cm environ, qui capte distance, Couleur, Mouvements de "passage" basiques (gauche, droite, haut, bas).
- une latence moyenne de 100ms via wifi.

Le code est ici : https://claude.la-station.info/s/HWyMJG98tYtksMT

J'ai commandé 2 capteurs mmWave (Radar 24Ghz) pour tester:

- [Waveshare HMMD](https://www.pi-shop.ch/human-micro-motion-detection-mmwave-sensor), range jusqu'a 6m  et un angle de 45°, voir [wiki](https://www.waveshare.com/wiki/HMMD_mmWave_Sensor#Detection_Range).
- [DFRobot SEN0557](https://www.pi-shop.ch/mmwave-24ghz-human-presence-sensing-module-6-meters) même caracteristiques, sauf un angle de 60°, [wiki](https://wiki.dfrobot.com/SKU_SEN0557_24GHz_Human_Presence_Sensing_Module#target_8).

Les deux ont une résolution qui dépend de l'algo utilisé, entre 20 et 70cm, mais cela affecte le range, et apparement ils fonctionnent même derrière une paroi, à voir si vraiment...

En ce qui concerne l'interface, 2-3 idées:

- Partie envoi de CC suivant algo (p.ex. lissage) avec paramètres (p.ex seuil min/max, fréquence d'envoi, ...).
- Partie envoi de notes (trigger) suivant seuils atteints.
- Partie midi avec midi channel, numéro de CC et range des notes.
- Aide pour le développement bienvenue, en plus c'est fun de faire du Web en pure C :-).

## Bref résumé du projet
Concevoir une installation en réalité augmentée, sans interface physique entre le public et le contenu numérique.
Il s'agira d'une sorte de logiciel de musique grandeur nature faisant la frontière entre l'art et la musique.
Chaque tableau représente un son : en entrant, le visiteur découvre une galerie où ses déplacement et son attitude influencent la musique produite par la salle.
Plus on s’approche d’une œuvre, plus elle s’anime et émet un son correspondant à son visuel.
L'oeuvre sonore évolue en fonction de la position des visiteurs dans l’espace.

## Dispositif
* n = 8 à 16 tableaux
* réagissent à la présence / mouvement entre 0,05m et 2m
* produisent des sons qui semblent venir du tableau
* sons de tous les tableaux déclenchés par 1 maitre (A. Live) => 
    Possibilité de sync pour perf à plusieurs
* Les capteurs doivent être le moins visible possible
* Ne pas donner l'image de *gadget tech*, on peut interagir sans équipement, ni instruction
* On ne touche pas les tableaux

## Interactions
Il serait intéressant de pouvoir capter (ré-ordonner si besoin) : 
1. Présence
2. Distance
3. Mouvements
    * idealement sur les 3 axes ?
    * vitesse ?
4. Nombre de personne
5. Combos / Easter Eggs

## Types de capteurs
@Bastien : Tu peux déjà supprimer ceux qui n'ont pas d'intérêt pour toi
* [Ultra-sons](https://www.bastelgarage.ch/capteur-de-distance-a-ultrasons-hc-sr05)
* [LaserToF](https://learn.adafruit.com/adafruit-vl53l4cd-time-of-flight-distance-sensor)
    * 4m de distance pour le [VL53L1X](https://www.sparkfun.com/sparkfun-distance-sensor-breakout-4-meter-vl53l1x-qwiic.html) et le [L5cx](https://www.sparkfun.com/sparkfun-qwiic-tof-imager-vl53l5cx.html)
* [IR](https://www.bastelgarage.ch/capteur-de-distance-infrarouge-sharp-2y0a21)
* [Gestures](https://www.sparkfun.com/zx-distance-and-gesture-sensor.html) ou [IR 2 axes + swipes](https://learn.sparkfun.com/tutorials/zx-distance-and-gesture-sensor-smd-hookup-guide)
* [FMCW](https://www.bastelgarage.ch/capteur-de-presence-de-personnes-xiao-24ghz-mmwave) ou [présence](https://www.bastelgarage.ch/kit-de-presence-de-personnes-radar-mmwave)
* [Radar microondes](https://www.bastelgarage.ch/module-de-capteur-radar-hb100)
* [Doppler](https://www.bastelgarage.ch/capteur-de-distance-vl53l0x-tof-jusqu-a-2m)
* [LiDar 360 (central? pour une vue d'ensemble ?)](https://www.bastelgarage.ch/rplidar-a1m8-r6-scanner-laser-360-degres)
* [LiDAr ligne](https://www.bastelgarage.ch/ydlidar-gs2-array-lineaire-solide-lidar-25-300mm-110)
* [Camera simple](https://www.bastelgarage.ch/esp32-cam-incl-ov2640-camera-3-814)
* Camera ligne ?
* [Camera "intelligente"](https://www.arducam.com/product/arducam-for-raspberry-pi-ai-camera-kit-imx500-all-in-one-pivistation-5-ai-camera-kit/)
* [(Capacitif (tactile))?](https://www.adafruit.com/product/1982)
* [Couleur](https://www.adafruit.com/product/1334)
* [Lumière](https://www.adafruit.com/product/1980)
* [Son](https://sensorkit.joy-it.net/fr/sensors/ky-038)

Reference vers les capteurs sparkfun : [https://www.sparkfun.com/sensors/distance.html](https://www.sparkfun.com/sensors/distance.html)

## Setup
### 1 tableau contient
* 1 HP cablé depuis le MC (Maitre Computeur), via ampli
* des capteurs
* 1 μc (microcontrolleur) (ESP32, *duino, RPi, ...) + wifi/BT

### Le maitre computeur (MC)
* Recoit les messages midi envoyés en wifi par les μc


### Software
## Sur le μc : 
* collecte des infos des capteurs
* transmission sans fil des info au MC
* conversion midi ?

## Sur le MC : 
* Récpetion infos capteurs 
* conversion midi
* Live traite messages midi (OSC?)
* Sorties audio

### Divers 
* PC, carte son avec n sorties indépendantes
* n amplis
* alimentation capteurs et μc

### Questions
* Qui construit le message midi ? (μc, MC)
* Si μc comment est-il transmis (BT ? je n'ai pas connaissance de MIDI over wifi)
* OSC plutôt que midi ? (transmission directe par ethernet(wifi), Dispo dans [Live](https://forum.ableton.com/viewtopic.php?t=242998))

### Inspiration 
Projets proche dont on pourrait reprendre des bouts

* https://learn.adafruit.com/midi-laser-harp-time-of-flight-sensors/overview
* https://www.instructables.com/AirDion/
* https://forum.arduino.cc/t/proximity-based-midi-controller/1243168
* https://github.com/AyAggarwal/auto-theramin
* https://www.instructables.com/Arduino-Midi-Controller-With-a-ZX-Distance-and-Ges/


## Dates clés
Le NIFFF a lieu du 5 au 12 juillet.
Le projet doit être terminé fin juin

