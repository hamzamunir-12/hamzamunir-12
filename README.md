# Muhammad Hamza Munir

**Electronics engineer · Robot operations at Korial · M.Eng. student at TU Darmstadt**

[Engineering portfolio](https://hamzamunir-12.github.io/) · [Interactive gain plot](https://hamzamunir-12.github.io/#overview) · [LinkedIn](https://www.linkedin.com/in/hamza-munir-35a22118a/) · [Email](mailto:munirhamza80@gmail.com)

When an inspection robot stops, I start with the timestamp. I compare ROS 2 recordings, sensor readings and Linux logs to find the first sign of trouble and give the engineering team a sequence they can reproduce.

I’m studying Information and Communication Engineering in Darmstadt. Before robotics, I worked on connected vehicles at Teltonika and led a four-person team building piezoelectric floor tiles at NED University.

## Robotics and perception

| Case study | My contribution |
| :--- | :--- |
| [Camera perception in rain](https://hamzamunir-12.github.io/#project/carissma) | Synchronized ROS recordings with rainfall data and compared image quality with AprilTag detection. |
| [Industrial inspection robots](https://hamzamunir-12.github.io/#project/robot-operations) | Investigated localization, sensor and connectivity issues using ROS 2 and Linux. |
| [Q-learning for Snake](https://hamzamunir-12.github.io/#project/q-learning) | Built a Python agent that learns how to move from game states and rewards. |

### How much can a camera still see in rain?

For the CARISSMA camera team, I tracked sharpness, brightness, contrast and entropy. A sharper image alone couldn’t tell me whether the detector could read a marker. I compared both results over the same time intervals.

1. **Synchronize** · Match camera frames to disdrometer readings using ROS timestamps.
2. **Measure** · Calculate four image metrics in OpenCV and check AprilTag detection.
3. **Inspect** · Compare the time series in Grafana and return to the original frames when detection changes.

## Electronics and circuit design

| Case study | My contribution |
| :--- | :--- |
| [AICD Lab at TU Darmstadt](https://hamzamunir-12.github.io/#project/analog-ic) | Designed an eight-setting gain stage and a 100 kHz filter in Cadence Virtuoso. |
| [Piezoelectric floor tiles](https://hamzamunir-12.github.io/#project/energy-tiles) | Led the capstone team and worked on rectification, battery monitoring and cloud logging. |
| [Transformer testing and PCB layout](https://hamzamunir-12.github.io/#project/electrical-testing) | Assisted with insulation and turns-ratio checks and prepared signal-processing board layouts. |

**AICD design note** · A right-half-plane zero reduced the amplifier’s phase margin. I added a nulling resistor and checked the extracted circuit. Across 128 simulated corners, the lowest phase margin was **55.86°** against a **55°** requirement at a 2 pF load.

## Vehicle IoT and automation

| Case study | My contribution |
| :--- | :--- |
| [Vehicle telematics](https://hamzamunir-12.github.io/#project/telematics) | Traced data from vehicle interfaces through fleet trackers and supported remote firmware updates. |
| [EV battery data over CAN](https://hamzamunir-12.github.io/#project/ev-battery) | Mapped battery management system parameters to vehicle trackers. |
| [PLC control and monitoring](https://hamzamunir-12.github.io/#project/plc-automation) | Wrote ladder logic and worked on machine communication and monitoring. |

[Browse all nine projects](https://hamzamunir-12.github.io/#projects) · [Explore skills by project](https://hamzamunir-12.github.io/#skills)
