
## 1. Copier les programmes localement

- Du dossier SVG2Gcode_converter, télécharger Gcode_Generator.py et SVG2Gcode.py
- Du dossier src, télécharger UI.py et test_unitaire.cpp

test_unitaire.cpp est le code qui doit être exécuté par le Esp32 alors que les autres fichiers sont destinés au Raspberry Pi 5

---

## 2. Vérifier la version de python

(notre code a été créer sur 3.13.2 aucune garantie du fonctionnement pour les futures versions)

- Ouvrir un terminal sur un Raspberry Pi 5
- python3 -version
- Si pas installé: sudo apt install python3 python3-pip3.13.2

---

## 3. Créer un environment Python

### Installation de l’application qui permet les environnements python 

- sudo apt install python3-venv 

### Activation de l’environnement

- python3 -m venv mon_env

### Installation des librairies nécessaires

- pip install subprocess time pyserial « INSERER AUTRES EXTENSIONS ICI »

### Notes

pySimpleGUI n’est plus disponible et a été discontinué, mais il est possible de trouver le logiciel archivé sur github.

---

## 4. Lancement du logiciel d’affichage

- python3 /chemin/vers/mon_programme.py

### Notes

S’assurer que le port associé au ESP32 et celui auquel il est connecté est le même dans le code et que l’ESP32 a le bon programme installé.  

Le terminal devrais afficher la communication entre l’ESP32 et le Raspberry PI 5 et le programme d’affichage UI devrait être allumé et connecté. Si un message apparait dans le terminal disant qu’il y a eu erreur de connexion, verifier le port de connexion et refaire l’étape 3.

---

## 5. Lancement d'une découpe

-

---

[Retour à l'accueil](Accueil)

[→ Exécution et dépannage](Exécution-et-dépannage)

[← Étapes de montage - électrique](Montage-électrique)