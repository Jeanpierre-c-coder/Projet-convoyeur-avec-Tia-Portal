# Projet Convoyeur — TIA Portal V17 (S7‑1200)

Ce paquet contient tout le nécessaire pour construire rapidement un projet TIA V17 simulable (PLCSIM) :
- **Tags/Hardware_IO.csv** : table d’E/S prête à importer.
- **SCL/DB_Variables.scl** : DB d’instance contenant états, compteurs et temporisateurs IEC (TON).
- **SCL/OB1_Convoyeur.scl** : programme SCL complet avec REGIONS, machine à états, anti-rebond, détection bourrage, compteur pièces.
- **HMI/HMI_guidelines.md** : consignes pour créer un écran WinCC (boutons/indicateurs).

## Étapes rapides (V17, S7‑1200)
1. Créer un projet **V17**, ajouter une CPU **S7‑1200** (ex : 1212C ou 1214C), laisser les options par défaut.
2. Dans **PLC Tags**, importer `Tags/Hardware_IO.csv` (nouvelle table **Hardware_IO**).
3. Créer un **DB global** nommé **Variables** → Coller le contenu de `SCL/DB_Variables.scl` (Language: SCL). Compiler.
4. Ouvrir **OB1** → passer en **SCL** → Coller le contenu de `SCL/OB1_Convoyeur.scl`. Compiler.
5. (Optionnel) Créer **HMI WinCC Unified/Advanced** et suivre `HMI/HMI_guidelines.md`.
6. Lancer **PLCSIM**, télécharger et **Start module**. Forcer les entrées si besoin pour tester (Start/Stop, capteurs).

> Remarque : les adresses E/S (%I/%Q) proposées conviennent à une 1212C de base. Adaptez-les à votre carte si nécessaire.
