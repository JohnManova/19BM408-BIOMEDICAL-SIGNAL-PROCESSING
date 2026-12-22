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
  <img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 57" src="https://github.com/user-attachments/assets/15ccfde0-bc2a-49e4-89ff-0c099a1ea82b" />


# MATLAB CODE :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 58" src="https://github.com/user-attachments/assets/4eb24b57-25ac-49dc-9dc6-b3ac239dd87a" />

# OUTPUT GRAPH :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 56 (1)" src="https://github.com/user-attachments/assets/baa87670-486d-4adb-8c14-5fb49255c6f8" />

# RESULT :
The FIR filter was designed using Rectangular window.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 58" src="https://github.com/user-attachments/assets/4eb24b57-25ac-49dc-9dc6-b3ac239dd87a" />
