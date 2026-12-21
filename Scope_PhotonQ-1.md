# Design and Experimental Verification of a Low-Cost FPGA-Controlled Photonic Qubit

### Scope: create a photonic qubit that can be controlled by python through FPGA. 

##### First scope: building the quantum processor/bit 
Quantum systems often require expensive and specialised equipment limiting access to lower level research. 
This project investigates the feasibility of developing an affordable, modular photonic quantum computing platform through the integration of optical, analog electronic, digital electronic and software systems. 

The proposed system will utilize spontaneous parametric down-conversion (SPDC) to generate correlated photon pairs, enabling the heralding of individual photons. Quantum information will be encoded in photon 
polarisation and manipulated using a sequence of motorised wave plates. A polarizing beam splitter and single-photon detectors will enable measurements in different polarization bases.

The electronic system will consist of custom-designed printed circuit boards for photon detection, signal amplification, bias generation, motor control and power distribution. An FPGA programmed in VHDL will 
provide photon coincidence detection, timing, hardware control and communication with a higher-level interface showing the qubit on a blush sphere. 


##### Second Scope: verifying the quantum processor/bit

Additionally the project would like to create a simulation of the given system with the electrical, mechanical and photonic parts all in the same simulation. This will be done through a specialised digital twin
made in python and chisel entirely, using existent schematic and simulation libraries. Getting measurements close to the simulation would prove a functioning qubit. 


##### Third Scope: calculate using the quantum processor/bit

Make a quantum library to tune the setup as well as to run quantum algorithms on the quantum bit/processor. Which would further prove a functioning qubit and thus conclude the project


### Future 

A easier and more affordable way to make the quantum bit would hopefully lead to an easier way to make more complex and entangled systems. 


##### References

- 
