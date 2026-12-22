# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program
<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 07 (2)" src="https://github.com/user-attachments/assets/178d9267-bd04-4c68-ae3b-c82108d59fb7" />

# MATLAB CODE :

<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 05 (1)" src="https://github.com/user-attachments/assets/3e9916ed-c931-4ee4-b295-b13fab193b14" />

# OUTPUT GRAPH :
<img width="1600" height="724" alt="WhatsApp Image 2026-12-19 at 09 59 05 (2)" src="https://github.com/user-attachments/assets/5ac3fe34-8731-466b-9551-ed2cbb1c56d5" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.
<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 06" src="https://github.com/user-attachments/assets/79a03a9b-1588-49b5-b5d6-ed230b300779" />




