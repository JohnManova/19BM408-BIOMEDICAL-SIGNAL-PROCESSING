# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program
<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 06 (3)" src="https://github.com/user-attachments/assets/43d7cb42-3d4c-40e9-9182-7de3b360c9a5" />


# MATLAB CODE:
<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 06 (2)" src="https://github.com/user-attachments/assets/8b4162c0-4792-40f9-836d-8a80fab2025e" />

# OUTPUT GRAPH :
<img width="2560" height="1440" alt="WhatsApp Image 2026-12-22 at 14 03 51" src="https://github.com/user-attachments/assets/11966bb4-0ff6-4121-9e60-c8c4216ff977" />


# RESULT:
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.

<img width="724" height="1600" alt="WhatsApp Image 2026-12-19 at 09 59 06 (2)" src="https://github.com/user-attachments/assets/8b4162c0-4792-40f9-836d-8a80fab2025e" />

