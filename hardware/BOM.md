# Bill of Materials

| Qty | Part | Role | Key specs | Status |
|---|---|---|---|---|
| 1 | STM32 Nucleo-F446RE | Low-level motor control | 180 MHz Cortex-M4F, 3.3 V logic | Have |
| 1 | Raspberry Pi 5 | ROS 2, LiDAR, SLAM | | Have |
| 1 | Cytron MDD3A | Dual DC motor driver | 4–16 V, 3 A cont. / 5 A peak per channel, PWM ≤ 20 kHz | Have |
| 2 | JGA25-371 DC12V 200RPM gearmotor w/ Hall encoder (SKU GS20179-03) | Drive wheels | 12 V, ~200 RPM no-load. Encoder CPR: _TBD (measure)_, gear ratio: _TBD_ | Have |
| 1 | Caster wheel | Third contact point | | |
| 1 | 3S LiPo 11.1 V | Main battery | 12.6 V full, keep above ~9.9 V | Preliminary |
| 1 | 5 V 5 A buck converter | Logic power (Pi 5 / Nucleo) | | Preliminary |
| – | 2D LiDAR | Mapping (Stage 5) | | Not chosen |

See [docs/stage1_motor_bringup.md](../docs/stage1_motor_bringup.md) for wiring and pinout.
