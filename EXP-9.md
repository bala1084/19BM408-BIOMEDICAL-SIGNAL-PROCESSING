# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1372" height="1429" alt="image" src="https://github.com/user-attachments/assets/4c91e9a2-2632-4a96-92ff-8c492c5c80ae" />
<img width="1237" height="1562" alt="image" src="https://github.com/user-attachments/assets/516eaca0-cd9c-4520-8f06-960f61aea3cb" />

# OUTPUT GRAPH :
<img width="1080" height="1394" alt="image" src="https://github.com/user-attachments/assets/9b896104-3eed-475e-ba9f-62c3d70a6574" />

# RESULT :
The FIR filter was designed using Hanning window.
