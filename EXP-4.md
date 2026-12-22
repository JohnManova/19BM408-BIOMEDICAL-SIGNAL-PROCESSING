# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 50" src="https://github.com/user-attachments/assets/558df9b9-e350-48e5-b546-9e215055db40" />

# MATLAB CODE :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 52 (1)" src="https://github.com/user-attachments/assets/50c514ab-1cb6-4b36-a8cf-622f8892d766" />

# OUTPUT GRAPH :
<img width="2560" height="1440" alt="WhatsApp Image 2026-12-22 at 14 03 53 (1)" src="https://github.com/user-attachments/assets/2fab79d2-f9bb-4e1e-a397-88989da9e9a2" />


# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 03 52" src="https://github.com/user-attachments/assets/a6cd0007-f6e3-4740-925a-45f8a8502c1a" />


