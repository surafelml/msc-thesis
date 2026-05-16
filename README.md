# Multi-Camera Multi-Target Tracking Using Relaxation Processes

MSc Thesis — Ca' Foscari University of Venice, March 2015.

**Author:** Surafel Melaku Lakew
**Supervisor:** Prof. Marcello Pelillo
**Co-Supervisor:** Prof. Andrea Prati

## Summary

- Tackles multi-camera, multi-target tracking — assigning consistent labels to moving targets across camera views.
- Frames the problem from a game-theoretic perspective using the relaxation labeling framework.
- Treats objects in one camera as labels for objects in another, extended via a replicated-labels approach to handle limited visibility across views.
- Targets are detected with a probabilistic occupancy map; the relaxation process iteratively refines local labelings using contextual compatibility until convergence.
- Evaluated on toy and standard datasets across occlusion and difficult-lighting scenarios; results are competitive with state-of-the-art tracking methods of the time.

## PDF

[`msc-thesis-lakew.pdf`](msc-thesis-lakew.pdf)
