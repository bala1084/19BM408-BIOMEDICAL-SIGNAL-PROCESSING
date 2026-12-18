# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1600" height="839" alt="image" src="https://github.com/user-attachments/assets/12304dbd-f3d7-4201-8455-926f89f40d46" />
<img width="965" height="1600" alt="image" src="https://github.com/user-attachments/assets/ee3a8962-aa7a-49cf-aa37-02a4f7892ecc" />
<img width="1398" height="1204" alt="image" src="https://github.com/user-attachments/assets/67e58ab0-95ea-4511-8516-3963b5662b7d" />

# OUTPUT GRAPH :
<img width="949" height="1600" alt="image" src="https://github.com/user-attachments/assets/9623a721-563b-42dc-a0ad-ad86179a4bbb" />

# RESULT :
The FIR filter was designed using Rectangular window.
