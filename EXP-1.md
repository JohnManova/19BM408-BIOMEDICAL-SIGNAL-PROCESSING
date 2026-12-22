/># GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program
<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 04" src="https://github.com/user-attachments/assets/4f41d071-b674-4e1e-bab8-bd7a69b1a216" />

# MATLAB CODE:
<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 04 (1)" src="https://github.com/user-attachments/assets/b144d04d-1f65-4dec-991e-65e6928d4ff0" />


# OUTPUT GRAPH:
<img width="1600" height="724" alt="WhatsApp Image 2026-12-19 at 09 59 07" src="https://github.com/user-attachments/assets/aa2eb2be-e34a-4411-a818-7b6e066926fb" />


# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.

<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 05" src="https://github.com/user-attachments/assets/77cd4853-3cb8-4e1d-a9e8-9e3fde04ffda" />


