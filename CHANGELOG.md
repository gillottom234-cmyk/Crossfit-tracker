# Changelog — CrossFit PR Tracker

Toutes les évolutions notables de l'application sont documentées ici.

## [v1.1.0] — 2026-12-30

### Nouveautés
- **Renommage des WODs et séances Force** :
  - Ajout d'un bouton crayon (`✎`) et d'une modale dédiée pour renommer les WODs sauvegardés (*Mes WODs*), l'historique WOD, le WOD actif, les séances Force sauvegardées, l'historique Force, la séance Force active, ainsi que les programmes Hyrox et Force.
- **Création & suivi de programme Prépa Hyrox** (`WOD` → `Hyrox`) :
  - Sélection de la division officielle (*Open Homme / Femme*, *Pro Homme / Femme*, *Doubles*) avec aide-mémoire des charges officielles des 8 stations.
  - Paramétrage complet : durée (`4`, `8` ou `12` semaines), fréquence (`3×` à `5×/sem`), niveau (*Découverte*, *Intermédiaire*, *Compétition*) et stations faibles à prioriser.
  - Périodisation en 4 phases : *Fondation Aérobie & Technique* → *Compromised Running & Force-Endurance* → *Spécifique & Simulations (Half / 3/4 Hyrox)* → *Affûtage (Taper) & Race Day*.
  - Suivi par semaine, barre de progression, lancement direct dans le chrono WOD et validation avec chrono/notes (ajoutée à l'historique).
- **Création & suivi de programme Force** (`Force` → `Programme`) :
  - Choix parmi les 17 mouvements avec détection automatique du 1RM depuis les PRs (ou saisie manuelle).
  - Choix de la fréquence (`1×` à `4×/sem`), de la durée (`4`, `6`, `8` semaines) et de la méthode : *Force Max (Prilepin / Hatch / HLM)*, *Base & Volume*, ou *5/3/1 Progressif (Wendler, TM 90 %)*.
  - Adaptation automatique selon le mouvement : schémas stricts 1–3 reps pour l'haltérophilie (*Snatch, Clean, Jerk, OHS*), gestion de la fatigue SNC pour le *Deadlift* à haute fréquence.
  - **Proposition de charge & suivi** : gamme d'échauffement calculée, charge cible arrondie au `2,5 kg`, validation directe (`✓ Valider`) ou encodage d'une **charge alternative** avec option de recalibrage automatique des séances suivantes et détection de nouveau PR enregistrable en un clic.

### Technique & PWA
- Mise à jour du Service Worker (`cf-tracker-v2`) avec stratégie *network-first* sur le fichier HTML (avec repli hors-ligne) pour que les mises à jour s'appliquent immédiatement sur mobile.
