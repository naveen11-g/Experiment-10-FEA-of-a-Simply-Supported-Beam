AIM;

To perform static finite element analysis of a simply supported beam.

PROCEDURE:



Open 3D Parts Creator and model the beam by sketching the cross-section and padding it to the beam length.

Open the Structural Model Creation app and create a new Finite Element Model from the beam part.

Apply the material AISI 1035 Steel to the beam.

Create the mesh by selecting the element type and the element size, then generate it.

Open the Structural Scenario Creation app and create a new Structural Scenario (static analysis).

Apply the pinned support at one end of the beam, restraining its translations.

Apply the roller support at the other end, leaving the translation along the beam length free.

Apply the Force (load) at the middle of the beam, specifying its magnitude and direction.

Click Simulate to run the analysis.

Open the results and plot the Displacement and von Mises Stress.

Note the maximum values from the plots, then save the simulation.

RESULT:

The given simulation was completed.

IMAGE:

<img width="1600" height="887" alt="WhatsApp Image 2026-12-19 at 3 31 04 PM" src="https://github.com/user-attachments/assets/2a53bf7d-94d1-499b-bffe-80aece17511d" />


FILE:

https://drive.google.com/file/d/1lRHuJvdMBPSLRHIDiH8oEAujngLE04c7/view?usp=drivesdk
