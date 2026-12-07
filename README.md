
**AIM:**
To design , implement and simulate  an integrator and differentiator circuits

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Signal Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K,100K,	2
7.	Capacitors	0.1µF,0.01µF	1
8.	Connecting wires and probes	As required	
9.  LT SPICE software

**THEORY:**

**INTEGRATOR**
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf

The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.

**DESIGN:**
 
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	

**DIFFEERENTIATOR:**

The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.

The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


**PROCEDURE:**
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

 
**INTEGRATOR:**
  **CIRCUIT DIAGRAM**

  <img width="450" height="242" alt="image" src="https://github.com/user-attachments/assets/d60dac1b-57e9-4a74-b16a-a1bdda547826" />



  **MODEL GRAPH:**

<img width="428" height="262" alt="image" src="https://github.com/user-attachments/assets/b320950c-aeb3-4712-a12b-46769c0c972e" />

<img width="456" height="313" alt="image" src="https://github.com/user-attachments/assets/6ead32ff-a639-41ef-81cd-a8174b38ee0d" />

<img width="927" height="1279" alt="image" src="https://github.com/user-attachments/assets/36fc8336-6037-4763-8e28-0334f3f5ffe9" />






  **TABULATION:**

  <img width="461" height="233" alt="image" src="https://github.com/user-attachments/assets/731bd5db-424d-4d05-951f-34ce9ef5a65d" />

 

**MODEL CALCULATION:**

**DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**

  <img width="447" height="397" alt="image" src="https://github.com/user-attachments/assets/4e81beb6-c55e-4957-96d6-1a221c0bd6e5" />



  **MODEL GRAPH:**
  <img width="437" height="421" alt="image" src="https://github.com/user-attachments/assets/8d070bd6-0304-43a1-acc4-f1fad7bbbd82" />

  <img width="570" height="743" alt="image" src="https://github.com/user-attachments/assets/e597a070-dd86-41b7-8956-aa74d76dc78a" />


  <img width="911" height="1280" alt="image" src="https://github.com/user-attachments/assets/b8d3adc0-19a4-46ec-8ee5-815b3af3b3fd" />






  **TABULATION:**
  <img width="441" height="267" alt="image" src="https://github.com/user-attachments/assets/16229e4b-9266-4081-abc8-86806267fdaa" />


 

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**

  <img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/459267a6-d34a-41d4-a313-ba9e4ebfc30e" />

  <img width="789" height="1280" alt="image" src="https://github.com/user-attachments/assets/b0b91e30-d97f-4bba-8f7a-3a2f0b1fc946" />

  <img width="941" height="1280" alt="image" src="https://github.com/user-attachments/assets/86e776c1-6357-4ee0-80e9-5cd980bb198c" />

  <img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/65d73929-b152-4e15-8704-1466054aa79d" />




  

**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
