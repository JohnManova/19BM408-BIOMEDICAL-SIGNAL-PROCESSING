# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 05" src="https://github.com/user-attachments/assets/e4a28758-ae63-477f-b4f9-fbbc8cea82f0" />
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 05 (1)" src="https://github.com/user-attachments/assets/6a83f730-1af5-4829-bb39-2f3d3255ca8d" />

# MATLAB CODE :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 06" src="https://github.com/user-attachments/assets/23f6a43c-14c0-4524-98aa-71e0e44a0e89" />

# OUTPUT GRAPH :
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 05 (2)" src="https://github.com/user-attachments/assets/a8be8e30-3055-4a1a-8a48-9c24344fdfbf" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.
<img width="1440" height="2560" alt="WhatsApp Image 2026-12-22 at 14 04 06 (1)" src="https://github.com/user-attachments/assets/720c8c89-be79-419c-a162-573befb4ed6b" />

