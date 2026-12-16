# Muhammad Hamza Munir

**Electronics engineer · Robot operations at Korial · M.Eng. student at TU Darmstadt**

[Portfolio](https://hamzamunir-12.github.io/)  /  [Nine case studies](https://hamzamunir-12.github.io/#projects)  /  [LinkedIn](https://www.linkedin.com/in/hamza-munir-35a22118a/)  /  [Email](mailto:munirhamza80@gmail.com)

When an inspection robot stops, I start with the timestamp. I compare ROS 2 recordings with sensor observations and Linux logs to find the first change in behaviour. I use that sequence to help engineers reproduce a fault.

I’m based in Darmstadt, where I study Information and Communication Engineering. My earlier work at Teltonika involved connecting vehicle sensors and mapping battery data over CAN.

## Academic projects

| Project | Question I investigated | Evidence |
| --- | --- | --- |
| [CARISSMA · TH Ingolstadt](https://hamzamunir-12.github.io/#project/carissma) | Could the camera still detect an AprilTag as rain changed the image? | I matched ROS frames to rainfall readings and compared detection with four OpenCV metrics. |
| [AICD Lab · TU Darmstadt](https://hamzamunir-12.github.io/#project/analog-ic) | Did the amplifier meet its stability target after layout? | After I added a nulling resistor, the minimum simulated phase margin was **55.86°** across 128 corners at 2 pF. The requirement was 55°. |
| [Piezoelectric tiles · NED](https://hamzamunir-12.github.io/#project/energy-tiles) | What did a footstep deliver to a load? | I led a four-person team and designed the rectifier board. We recorded **5 mA** in one LED load test. Energy per step requires voltage and current over time. |
| [Q-learning · Python](https://hamzamunir-12.github.io/#project/q-learning) | How does one move change the next decision? | I built a 20 × 20 Pygame environment and trained a tabular agent. The case study includes an interactive example of one update. |

### Which amplifier setting was closest to its limit?

The smallest gain setting left the least room for variation. At code `000`, the maximum simulated gain was 0.927 dB against an upper limit of 1.5 dB. That left **0.573 dB** of headroom.

<details>
<summary>Reproduce the check for all eight settings in Python</summary>

This short analysis uses our AICD group report’s Table A.5. Each range covers 16 gain corners. The separate phase-margin check above covers 128 corners.

```python
# Post-layout gain ranges in dB, ordered by the three-bit control code.
ranges = [
    (0.2755, 0.927), (3.207, 3.690), (6.143, 6.495), (9.093, 9.346),
    (12.05, 12.24), (15.02, 15.15), (18.00, 18.09), (20.97, 21.04),
]

for code, (low, high) in enumerate(ranges):
    target = 3 * code
    headroom = 1.5 - max(abs(low - target), abs(high - target))
    print(f"{code:03b}  {headroom:.3f} dB")
```

This checks the reported simulation data. It requires only Python 3 and does not run Cadence.

</details>

[Explore all eight gain settings](https://hamzamunir-12.github.io/#overview) · [TU Darmstadt lab description](https://www.etit.tu-darmstadt.de/ies/teaching_ies/courses_ies/labs_ies/index.en.jsp)

## Industry experience

**Korial · Robot Operations & Support**  /  Darmstadt, Germany

I supervise inspection missions, investigate localization and connectivity problems, and document reproducible steps for QA. [Robot diagnostics](https://hamzamunir-12.github.io/#project/robot-operations)

**Teltonika · IoT Solution Engineer**  /  Pakistan

I configured vehicle trackers and integrated fuel and temperature sensors. I also mapped EV battery signals over CAN. A tracker can be online and still report the wrong value, so I check the signal mapping separately from the cellular link. [Vehicle telematics](https://hamzamunir-12.github.io/#project/telematics) · [Battery integration](https://hamzamunir-12.github.io/#project/ev-battery)

**Engineering internships**  /  Pakistan

At Mindstorm Engineering I wrote [PLC ladder logic](https://hamzamunir-12.github.io/#project/plc-automation). At Karachi Shipyard I assisted with [transformer testing and PCB layout](https://hamzamunir-12.github.io/#project/electrical-testing).

[Explore skills by project](https://hamzamunir-12.github.io/#skills) · [Education and work history](https://hamzamunir-12.github.io/#experience)
