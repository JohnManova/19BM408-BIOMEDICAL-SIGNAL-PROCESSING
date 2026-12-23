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
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 58 (1)" src="https://github.com/user-attachments/assets/4a197478-495a-4054-9352-3950932fd7d1" />

# MATLAB CODE :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 59 (1)" src="https://github.com/user-attachments/assets/0feb2fc1-df93-47c8-9fb3-25d2397cc153" />

# OUTPUT GRAPH :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 59" src="https://github.com/user-attachments/assets/71bcece6-3c39-477c-adf2-25fcf4970a0f" />

# RESULT :
The FIR filter was designed using Hamming window .

<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 59 (1)" src="https://github.com/user-attachments/assets/07696dbb-79d4-4556-ba4c-7fe3fe196a55" />
