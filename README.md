# EXP-3-CHARACTERISTICS-STUDY-OF-METAL-OXIDE-SEMICONDUCTOR-FIELD-EFFECT-TRANSISTOR-MOSFET-
1. AIM

To simulate the drain and transfer characteristics of a MOSFET using LTspice software and to determine its drain resistance and transconductance.

2. APPARATUS / SOFTWARE REQUIRED

•	PC/Laptop
•	LTspice simulation software
•	MOSFET device/model
•	DC voltage sources
•	Voltage/current probes
3. THEORY

3.1 Transfer Characteristics

In MOSFET applications, the input signal is the gate-to-source voltage VGS and the output is the drain current ID. The ability of a MOSFET to amplify the signal is given by the output/input ratio called transconductance.
Transconductance:

gm = dID / dVGS    (with VDS kept constant)
The transfer characteristic represents the relationship between ID and VGS for a constant VDS.
3.2 Drain Characteristics

A MOSFET operates in three regions:
1.	Cut-off region

2.	Linear/Ohmic region

3.	Saturation region
Cut-off Region: The MOSFET is in cut-off when VGS < VT. The drain current is approximately zero.
Linear Region: The MOSFET operates in the linear region when VGS > VT and VDS < (VGS − VT).
Saturation Region: The MOSFET operates in saturation when VGS > VT and VDS ≥ (VGS − VT).
Drain resistance is obtained from the slope of the drain characteristic:
rd = dVDS / dID    (with VGS kept constant)

4. CIRCUIT DIAGRAM

A. Transfer Characteristics – Connect the MOSFET circuit in LTspice. VGS is varied while maintaining a constant VDS, and the corresponding ID is observed.
<img width="1920" height="397" alt="ED(EXP3) circuit" src="https://github.com/user-attachments/assets/49fbbef5-bd8f-4fc9-82b0-525fb1fdd98d" />

B. Drain Characteristics – Connect the MOSFET circuit in LTspice. VDS is varied for different constant values of VGS, and the corresponding ID is observed.


5. PROCEDURE

A. Transfer Characteristics

1.	Connect the MOSFET circuit as per the circuit diagram in LTspice.

2.	Set the required VGS and VDS values.

3.	Set the required DC sweep parameters and secondary values.

4.	Place the voltage/current probe at the required terminal of the MOSFET.

5.	Run the simulation.

6.	Observe and plot the relationship between ID and VGS.

7.	Determine the transconductance gm from the slope of the transfer characteristic.

B. Drain Characteristics

8.	Connect the MOSFET circuit as per the circuit diagram in LTspice.

9.	Set the required VGS and VDS values.

10.	Set the required DC sweep parameters and secondary sweep values.

11.	Place the voltage/current probe at the required terminal of the MOSFET.

12.	Run the simulation.

13.	Observe and plot the relationship between ID and VDS for different values of VGS.

14.	Identify the cut-off, linear and saturation regions.

15.	Determine the drain resistance rd from the slope of the drain characteristic.

8. CALCULATIONS/GRAPH
<img width="1920" height="459" alt="ED(EXP3) graph" src="https://github.com/user-attachments/assets/07f6a07c-bf9b-4681-acf3-dce69eb3c1f7" />

9. RESULT

Thus, the drain and transfer characteristics of the MOSFET were simulated using LTspice. The values of transconductance (gm) and drain resistance (rd) were determined from the respective characteristics.

10. PRECAUTIONS

•	Check the MOSFET terminal connections before starting the simulation.
•	Use appropriate voltage sweep limits.
•	Keep VDS constant while obtaining transfer characteristics.
•	Keep VGS constant for each drain-characteristic curve.
