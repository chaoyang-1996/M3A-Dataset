# M3A-Dataset
A multi-sensor dataset containing a high-precision fiber-optic integrated navigation system,  MEMS-IMUs, and an angular accelerometer


An experimental setup is designed, which mainly includes three parts: a set of four MEMS inertial measurement units (IMUs) of model JY61P, a self-developed angular accelerometer, and a high-precision fiber IMU. The maximum range of the MEMS gyroscope in JY61P is 2000 °/s, the bias error is 1 °/s, and the output frequency is 100 Hz. The maximum measurement value of the self-developed angular accelerometer is 25,000 °/s^2, and the relative error is less than 0.5%. The output frequency of the angular accelerometer is 400 Hz. In addition, the fiber IMU operates at an output frequency of 50 Hz, with a heading angle measurement accuracy of 0.06◦ and roll/pitch angle measurement accuracy of 0.03◦, and is utilized as the attitude ground truth.

All sensors are rigidly connected, and sensor calibration has been performed to ensure that they can measure angular motion along the same axis. Meanwhile, the data from the above sensors are uniformly interpolated and synchronized to 50 Hz to facilitate subsequent data analysis. In this work, data with varying rotational speeds and amplitudes using different platforms are collected.
