# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 03 (1)" src="https://github.com/user-attachments/assets/2a62517e-f181-4fa4-8621-73e8435aab1a" />
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 03 (2)" src="https://github.com/user-attachments/assets/2ec77ae1-fcd7-424c-bdd8-54b3b45b010f" />

# MATLAB CODE :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 04 (1)" src="https://github.com/user-attachments/assets/72123071-b2ef-4e2e-ac36-ac3afac55da9" />

# OUTPUT GRAPH :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 03" src="https://github.com/user-attachments/assets/b27f3ec8-6b20-4e93-a04b-c77d09908ce3" />

# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 04 (2)" src="https://github.com/user-attachments/assets/4a955221-89d9-49df-8e70-6870bfb2a93d" />

