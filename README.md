# Cycling Lab Calculator

Outil d'analyse cycliste réservé aux membres du coaching Cycling Lab.

## Contenu

Trois calculateurs unifiés dans une seule page (toggle, état préservé entre les onglets) :

- **Calculateur GPX** — charge un fichier GPX, calcule le meilleur chrono possible à partir de la PPR du cycliste (3 records de puissance) et permet de moduler la répartition de l'effort entre montée et plat.
- **Perf segment** — analyse d'un segment seul (vitesse, VAM, durée cible, décomposition des résistances).
- **Puissance Lim** — modélisation Power Law de Riegel pour visualiser la courbe PPR, l'indice E et calculer durée ↔ puissance.

## Usage

Servir le dossier en statique :

```bash
python3 -m http.server 8765
```

Puis ouvrir `http://localhost:8765/cyclinglabcalculator.html`.

## Modèle de calcul

- Power-Law de Riegel : `P(T) = S × T^(E−1)`
- Équilibre des forces : `P = (Fg + Fr)·v + ½·CdA·ρ·v³` résolu par bisection
- Optimisation par phase : chaque phase à sa PPR-max pour sa propre durée, modulation par ratio P_montée / P_plat
- Descente : `P = 0`, vitesse = `min(terminale, plafond pilote)`
