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
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 00" src="https://github.com/user-attachments/assets/9cf342d0-7ab6-401a-a577-8ee2fcd8dee3" />

# MATLAB CODE :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 00 (2)" src="https://github.com/user-attachments/assets/56a472b5-17db-4066-844b-0c514e09904a" />

# OUTPUT GRAPH :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 00 (1)" src="https://github.com/user-attachments/assets/d0d54763-a47e-4bfc-b076-9319712b2e61" />

# RESULT :
The FIR filter was designed using Hanning window.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 02 (1)" src="https://github.com/user-attachments/assets/497d5139-fa48-4d62-9bb3-257bb0977d9b" />

