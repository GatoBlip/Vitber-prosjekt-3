Readme

Authors: Erik Haddon, Johannes Strømberg, Herman Halvorsen Berggreen
All members have contributed equally to the project, and are familiar with all parts.

Libraries used:
Numpy, scipy, matplotlib.

NTNU
TMA4320 - Introduction to scientific computing

Project 3 - The Josephson effect
Using numerical methods model current between two superconductors of different phase. 

The assignment is course material, and is not included in this repository.

This project is done in Norwegian.
Commentaries and code is written with norwegian words, so the rest of the description will be in Norwegian.

Oppgave 1.
Vi utforsker numeriske metoder.
Vi bruker Runge_Kutta 3(2) med adaptiv steglengdende til å løse en gitt ODE.
Vi bruker Sekantmetoden til å finne 0-punkt til en fuksjon.
Vi bruker skytemetoden til løse en ODE.
Vi bruker scipy.integrate.solve.bvp til å løse samme oppgave som over.

Oppgave 2
Vi bruker Usadel-likningene, og manipulerer de 8 ukjente fra matriiselikninger til vektorlikninger, og setter opp ODE-er vi kan løse med Solve_bvp.
Usadellikningene brukes til å regne ut tilstandstetthet for metaller, og hjelper oss med å modellere strøm.
Vi løser for tilstandstetthet for to forskjellige randbetingelser.
TIl slutt plotter vi strømtetthet, for forskjellige faseforksjeller 
