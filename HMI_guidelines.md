# HMI WinCC — Guideline rapide
- **Boutons** (Bind → tags PLC) :
  - Start → `boStart_IN`
  - Stop  → `boStop_IN`
  - Reset → `boReset_IN`
  - Auto/Manu (Toggle) → `boModeAuto_IN` (Switch)
- **Indicateurs** :
  - Run (vert)   ← `boMotorRun_OUT`
  - Fault (rouge)← `boFault_OUT`
- **Affichages** :
  - Compteur pièces ← `Variables.diPieceCount` (PLC tag externe vers DB)

> Ajoutez un bouton "Simuler pièce" si pas de capteurs : utilisez un bouton momentané lié à `boPE_In_IN`.
