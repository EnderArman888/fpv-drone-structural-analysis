# Rauxa — Composite FPV Racing Drone (Structural Design & FEA)

Structural design, orthotropic composite layup modeling, and finite element validation of **Rauxa**, a carbon-fiber FPV racing drone developed within the **UPC Space Program (Atlas Mission)** for the **Student Air Race**.

The project covered the complete hardware development loop: parametric CAD modeling, composite laminate definition, static structural simulation, physical fabrication, and field flight testing.

## Engineering Workflow & Results

* **Airframe CAD & Lightweighting (`CATIA V5`):** Designed a modular multi-plate chassis and detachable arm geometry, achieving an approximate **30% arm weight reduction** while maintaining motor-mount alignment and structural stiffness.
* **Composite Layup Definition (`ANSYS ACP`):** Configured local material coordinate systems (`Rosettes`) aligned with each arm's primary load path, defined `Oriented Selection Sets` and multi-ply `Modeling Groups`, and generated ply-wise solid extrusions (`Analysis Ply Wise`) with laminate thicknesses ranging from **2 mm to 6 mm**.
* **Static Structural Validation (`ANSYS Mechanical`):** Coupled the imported orthotropic plies into a static structural FEA setup (`Fixed Support` at the central frame and peak thrust loads applied at all four motor mounts), confirming high structural rigidity with a maximum tip deflection of **0.94 mm**.
* **Prototyping & Flight Testing:** Manufactured the carbon-fiber composite components, assembled the propulsion system and custom wiring harnesses, and validated airframe durability across bench and outdoor flight-test campaigns.

## CAD & Renders

![Rauxa CAD 1](Picture_Rauxa_1.jpeg)
![Rauxa CAD 2](Picture_Rauxa_2.jpeg)
![Rauxa CAD 3](Picture_Rauxa_3.jpeg)
![Rauxa CAD 4](Picture_Rauxa_4.jpeg)

## Composite Layup & FEA Simulations

### ANSYS ACP-Pre (Laminate & Thickness Distribution)
![ACP Screenshot](ACP%20Screenshot.png)

### ANSYS Mechanical (Total Deformation under Motor Thrust)
![Simulation Results](Simulation%20Results.png)

## Built Prototype & Student Air Race

![Rauxa at Student Air Race](Rauxa%20SAR.jpeg)
![Me with Rauxa](Me%20with%20the%20drone.jpg)

## Tools & Methods
* **CAD:** CATIA V5, ANSYS
* **Control:** Ardupilot
* **Composites & FEA:** ANSYS Composite PrepPost (ACP-Pre), ANSYS Mechanical (Static Structural)
* **Hardware:** Carbon-fiber composite layup, custom electronics integration, and flight testing
