# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1600" height="904" alt="image" src="https://github.com/user-attachments/assets/f6f7ccd9-e080-4f0c-af84-18ab46823376" />
<img width="1067" height="1600" alt="image" src="https://github.com/user-attachments/assets/00753b79-a717-4ccc-9107-4337e3fb560d" />

# OUTPUT GRAPH :
<img width="1014" height="1600" alt="image" src="https://github.com/user-attachments/assets/2e8a6d61-fe39-4ae3-b1ba-9099cd47d911" />

# RESULT :
The FIR filter was designed using Hamming window .

