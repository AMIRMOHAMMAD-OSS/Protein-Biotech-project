# Modeling substrate binding in YpfH esterase

For our Protein Biotechnology course, Pedram Daliri and I designed six variants of the *E. coli* esterase YpfH. We asked whether they could bind *p*-nitrophenyl acetate (pNPA) more tightly than the wild type.

## Designed structures

I used RFdiffusion and ProteinMPNN during the design stage. Each model shows the changed amino acid in green.

![Six YpfH variants with the changed amino acid highlighted in green and the binding pocket in pink and orange](figures/presentation/ypfh-variants.png)

## Metrics

For each structure, we compared 100 poses predicted by DiffDock. We examined docking confidence, substrate contacts and the angle of approach. The **reactive fraction** is the percentage of poses that met our geometric criteria for a reaction.

| Predicted pNPA positions | Angle of approach |
|:---:|:---:|
| ![Predicted positions of pNPA overlaid on the YpfH structure](figures/presentation/docking-poses.jpg) | ![Diagram showing the angle between the substrate and the catalytic serine](figures/presentation/substrate-orientation.jpg) |

## Results

The reactive fraction ranged from **1% to 8%** across the six variants. Four exceeded the wild-type value of **2%**. These predictions alone cannot establish tighter binding or higher enzyme activity.

![Reactive fraction for the six variants and wild-type YpfH, labeled WT](figures/project4_figures/bar_reactive_fraction.png)

![Heatmap comparing wild-type YpfH and all six variants across ten metrics](figures/presentation/variant-comparison.png)

*Each column has its own scale. Darker blue indicates a more favorable value within that column.*

[Final presentation (PPTX)](protein%20pro%20%281%29.pptx) · [Results table (CSV)](results/mutant_leaderboard_extended_sorted.csv) · [All figures](figures/)
