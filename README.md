# DC to DC BUCK Converter

The project involved the design, simulation, and experimental analysis of a DC–DC buck converter to study its performance under varying operating conditions. The primary objective was to analyze the behavior of circuit waveforms, evaluate the converter’s efficiency, and determine the Total Harmonic Distortion (THD) of the hardware setup.

Simulation Phase

Initially, the converter circuit was simulated using MATLAB/Simulink and PLECS to understand the system’s dynamic response and verify the theoretical design parameters. The open-loop model was first developed to observe the switching characteristics, inductor current, and output voltage ripple. The simulation results helped in selecting the appropriate component ratings and refining the design before hardware implementation.

Hardware Implementation

Following successful simulation, a hardware prototype of the buck converter was developed. The MOSFET gate pulses were generated using a Wavect controller, which interfaced with a custom-designed driver board. The driver board was designed in Altium Designer and later fabricated on a PCB using a local PCB printing setup.

The system was tested initially in open-loop configuration, using a Chroma programmable power supply to provide the variable DC input (0–48 V). An electronic load was used to emulate different load conditions. Waveforms of input and output voltages and currents were captured and analyzed using a power analyzer, while the MOSFET gate signals were monitored using an oscilloscope to verify correct pulse generation and timing.

During initial testing, one of the gate pulse patterns was found to be inconsistent. The issue was identified and rectified by adjusting the pulse timing parameters within the Wavect controller configuration. After resolving this, the setup was transitioned to a closed-loop configuration to achieve voltage regulation and improved dynamic response.

Analysis and Results

The hardware setup was thoroughly analyzed for:

Output voltage and current waveforms

Switching behavior of MOSFETs

Efficiency under different load and input conditions

THD of the output voltage to assess power quality

The experimental results were then compared with the simulation outcomes, showing close agreement and validating the converter design.
