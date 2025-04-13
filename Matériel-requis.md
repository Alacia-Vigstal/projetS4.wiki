
## Structure mécanique (à modifier)

| Composant                    | Quantité | Remarques                       |
|------------------------------|----------|---------------------------------|
| Pates                        | 4        | Imprimées à partir des fichiers Onshape             |
| Extrudés d'aluminium 20x40   | 5        | Les trous doivent être taraudés              |
| Insertions pour les extrudés      |         | Avec contrôle STEP/DIR          |
| Vis M4                       |         | X, Y (gauche/droite), Z, ZRot   |
| Vis M5                       |         | Homing Z par détection de poids |
| Vis à bois                   |         | Pour l’envoi des G-code         |
| Boitiers de déplacemnts en y | 2        | Imprimées à partir des fichiers Onshape             |
| Boitiers de déplacemnts en x | 1        | Imprimées à partir des fichiers Onshape             |
| Roues en V                   | 12       | Imprimées à partir des fichiers Onshape             |
| Courroies dentées            | 3        |              |
| Effecteur                    | 1        | Imprimées à partir des fichiers Onshape             |
| Attaches imprimées           | 6        | Imprimées à partir des fichiers Onshape             |
| Boites électriques           | 2        | Imprimées à partir des fichiers Onshape             |
| autres...                    |         |              |

---

## Électronique (motorisation et contrôle)

| Composant                    | Quantité | Remarques                       |
|------------------------------|----------|---------------------------------|
| Moteurs pas à pas NEMA 17    | 5        | Un à deux pour chaque axe              |
| Drivers TMC2209 / A4988      | 5        | Avec contrôle STEP/DIR          |
| Fins de course               | 8        | X, Y (gauche/droite), Z, Z en rotation   |
| Cellule de charge            | 1        | Zéro en Z par détection de poids |

---

## Exécution logiciel (contrôleurs)

| Composant                    | Quantité | Remarques                       |
|------------------------------|----------|---------------------------------|
| ESP32                        | 1        | Contrôleur principal            |
| Raspberry Pi                 | 1        | Pour la génération et l’envoi des G-code         |

---

Étapes d'assemblage;

[Retour à l'accueil](Accueil)

[→ Étapes de montage - mécanique](Montage-mécanique)