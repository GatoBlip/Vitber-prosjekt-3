Readme

Authors: Erik Haddon, Johannes Strømberg, Herman Halvorsen Berggreen

NTNU
TMA4320 - Introduction to scientific computing

Project 3
Using numerical methods model current between two superconductors of different phase. 

This project is done in Norwegian.
Commentaries and code is written with norwegian words, so the rest of the description will be in Norwegian.




The density of
states is the number of available states for electrons with a given energy. 

The Fermi energy is the energy difference between the highest and lowest occupied electronic states
at zero temperature. Generally, materials with a high density of states near the Fermi energy are
good conductors.

Superconductors do not have electrons near the Fermi energy, but can nevertheless
conduct currents because the Cooper pairs have energies close to the Fermi energy. The gap in the
density of states is related to the superconducting order parameter, which is another important concept
in condensed matter physics. The order parameter characterizes order. For superconductors, ”order”
means that there exist Cooper pairs and the gap |∆| is nonzero. ”No order” means that there is no
superconductivity and no Cooper pairs, and there is no gap in the density of states (|∆| = 0). The
superconducting order parameter ∆ is in general a complex number, and it is defined as follows:
∆=|∆|eiϕ

 However, as we will see in this project, a phase
difference between two superconductors separated by a barrier (a Josephson junction, see Fig. 2)
causes a current to flow between them. This is called the Josephson effect
