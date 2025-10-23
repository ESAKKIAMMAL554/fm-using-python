Aim:

To implement and analyze frequency modulation (FM) using Python's NumPy and Matplotlib libraries.

Apparatus Required:
1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer

Theory:

Frequency Modulation (FM) is a method of transmitting information over a carrier wave by varying its frequency in accordance with the amplitude of the input signal (message signal).
The frequency of the carrier wave is varied according to the instantaneous amplitude of the message signal. 
The general form of an FM signal is:
          s(t) = A_{c} * cos[2pi*f_{c}*t + 2pi*Delta*f * integrate m(tau) dtau from 0 to t]

Where:

Ac is the amplitude modulation of the carrier signal.
Fc is the frequency of the carrier signal.
Delta f is the frequency deviation,which indiates the maximum shift from the carrier frequency.
m(t) is the message signal.
t is time.

Algorithm:

1.	Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
2.	Generate Time Axis: Create a time vector for the signal duration.
3.	Generate Message Signal: Define the message signal as a cosine wave.
4.	Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
5.	Generate FM Signal: Apply the FM modulation formula to obtain the modulated signal.
6.	Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.
Program:
```import numpy as np
import matplotlib.pyplot as plt
Am = 3.5
fm = 244
Ac = 6.10
fc = 2440
fs = 24400
B = 2.7
t = np.arange(0, 2/fm, 1/fs)
m = Am * np.cos(2 * np.pi * fm * t)
c = Ac * np.cos(2 * np.pi * fc * t)
efm = Ac * np.cos((2 * np.pi * fc * t) + (B * np.sin(2 * np.pi * fm * t)))
plt.figure(figsize=(10, 8))
plt.subplot(3, 1, 1)
plt.plot(t, m)
plt.subplot(3, 1, 2)
plt.plot(t, c)
plt.subplot(3, 1, 3)
plt.plot(t, efm)
plt.tight_layout()
plt.show()
```
Output:
<img width="1102" height="564" alt="Screenshot 2025-10-23 193153" src="https://github.com/user-attachments/assets/5a1c6612-e0d5-4a88-9eb6-3ef92b17f8cb" />
<img width="1052" height="281" alt="Screenshot 2025-10-23 193204" src="https://github.com/user-attachments/assets/afb9cb96-43d5-4a22-8ce3-227e5cb46464" />

Tabulation:
![WhatsApp Image 2025-10-23 at 19 33 40_ab9a10a6](https://github.com/user-attachments/assets/452a7200-acce-4c4d-b852-3c28e9c7ffc9)
![WhatsApp Image 2025-10-23 at 19 34 37_efb83fcf](https://github.com/user-attachments/assets/ab70b1a1-4571-4948-9ac5-cd9fac52840b)

Result:

The message signal, carrier signal, and frequency modulated (FM) signal will be displayed in separate plots. The modulated signal will show frequency variations corresponding to the amplitude of the message 
signal.
