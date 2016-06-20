Power quality is the ability of a power grid to supply clean & stable power to the consumer. A voltage/current signal is essentially an amalgamation of several different frequency components of the fundamental frequency(50 Hz or 60 Hz) & these components are multiples of the fundamental. The higher the magnitude of these components, the more is the harmonic content & subsequently the harmonic distortion of the signal.

A simple way to analyse the harmonic content of a signal is to obtain the Fast Fourier Transform(FFT) of the signal & obtain all the different frequency components & observe their magnitude.

Total Harmonic Distortion(THD) is calculated as (sqrt(V2^2 + V3^2 + V4^2 + ..... Vn^2))/ V1

where V1, V2, V3, .... Vn are the magnitudes of the different components of the signal under study, in this case the signal being the voltage(or current) obtained from the input mains.

Finally, power quality can be obtained as,

PQ = (1 - THD) * 100 %

In this project, we need to create a module/library which takes a signal as an input & calculates the power quality for a user specified duration, i.e. the user must be able to tell the duration for which he needs the data & at what intervals. 