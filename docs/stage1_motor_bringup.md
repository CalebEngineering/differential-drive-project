# Stage 1: STM32 Motor Control Bring-Up

**Goal:** both wheels hold a commanded speed using closed-loop PID on the STM32.

**Done when:** each wheel tracks these setpoints (left/right, in wheel RPM): **100/100, 100/50 and 50/100**.
For each one, record rise time, settling time, steady-state error and overshoot, plus how the wheel responds to a load (pinch the wheel or put the robot on the floor).

Work through the steps in order. Each step ends with a **check** so you know it works before you build on it.
If a check fails, stop and fix it. Don't move on until it passes.

---

## 1. Hardware

| Part | What it does | Key numbers |
|---|---|---|
| STM32 Nucleo-F446RE | Low-level controller (PWM, encoders, PID) | 3.3 V logic, up to 180 MHz |
| Cytron MDD3A | Dual H-bridge motor driver | 4–16 V motor supply, 3 A continuous / 5 A peak per channel, 1.8/3.3/5 V logic inputs, PWM up to 20 kHz ([datasheet](https://cdn.shopify.com/s/files/1/0176/3274/files/MDD3A_Datasheet.pdf)) |
| 2 × JGA25-371 DC12V 200RPM gearmotor with Hall encoder (SKU GS20179-03) | Drive wheels | 12 V, about 200 RPM at the output shaft with no load. Encoder PPR and gear ratio still to be confirmed (Step 6) |
| 3S LiPo (11.1 V nominal, 12.6 V full) | Motor power | Within the MDD3A's 16 V limit |

### How the MDD3A controls direction

The MDD3A has **no direction pin**. Each motor has two inputs (M1A/M1B for motor 1, M2A/M2B for motor 2):

| xA | xB | Motor |
|---|---|---|
| PWM | LOW | Forward, speed set by duty cycle |
| LOW | PWM | Reverse, speed set by duty cycle |
| LOW | LOW | Brake |

This means you need **4 PWM channels** (2 per motor), not 2 PWM pins plus 2 GPIO direction pins.
The firmware picks which input gets the PWM based on the sign of the command and holds the other one at 0 %.

### Motor and encoder wires

These motors usually have a 6-wire cable. The colours below are the most common layout, but **check the label or the seller's diagram for your motors before you power anything**:

| Typical colour | Signal |
|---|---|
| Red | Motor + (to MDD3A M1A/M2A output terminal) |
| White | Motor − (to MDD3A M1B/M2B output terminal) |
| Blue | Encoder VCC (3.3–5 V) |
| Black | Encoder GND |
| Yellow | Encoder channel A |
| Green | Encoder channel B |

**Power the encoders from the Nucleo's 3.3 V pin.** The encoder outputs then switch between 0 and 3.3 V, which is safe for any STM32 pin.
(Many F446 pins also tolerate 5 V, but 3.3 V avoids having to check every pin.)

---

## 2. Pin map

Why these pins: each job needs a timer whose channels can reach the pins, and the pins must not clash with the board's built-in parts
(PA2/PA3 = USB serial through the ST-LINK, PA5 = green LED, PC13 = blue button).

| Function | Timer / channel | Pin | Nucleo header |
|---|---|---|---|
| Left motor M1A (PWM) | TIM3_CH1 | PA6 | D12 |
| Left motor M1B (PWM) | TIM3_CH2 | PA7 | D11 |
| Right motor M2A (PWM) | TIM3_CH3 | PB0 | A3 |
| Right motor M2B (PWM) | TIM3_CH4 | PB1 | CN10 pin 24 (morpho) |
| Left encoder A | TIM2_CH1 | PA0 | A0 |
| Left encoder B | TIM2_CH2 | PA1 | A1 |
| Right encoder A | TIM4_CH1 | PB6 | D10 |
| Right encoder B | TIM4_CH2 | PB7 | CN7 pin 21 (morpho) |
| Control loop tick | TIM6 (interrupt only, no pin) | – | – |
| Debug serial (115200 baud) | USART2 | PA2 / PA3 | via USB (ST-LINK virtual COM port) |

All 4 PWM outputs come from **one timer (TIM3)**, so they share a single frequency and stay in sync.
Each encoder gets **its own timer in encoder mode**, so the hardware counts every edge for you with no CPU work and no missed pulses.

### Wiring summary

```
LiPo + ──► MDD3A VB+          LiPo − ──► MDD3A VB−
MDD3A GND ◄──────────────────► Nucleo GND   (common ground is required!)
Nucleo PA6/PA7/PB0/PB1 ──► MDD3A M1A/M1B/M2A/M2B inputs
MDD3A motor outputs ──► motor red/white wires
Nucleo 3V3 ──► both encoder VCC     Nucleo GND ──► both encoder GND
Encoder A/B wires ──► PA0/PA1 (left), PB6/PB7 (right)
```

During Stage 1, power the Nucleo **from USB only**. Don't also connect the 5 V buck to the Nucleo yet. Feeding two 5 V sources at once can back-power your PC's USB port.
Switching the Nucleo over to battery power (E5V and jumper settings) can wait until the robot needs to drive untethered.

---

## 3. CubeIDE project setup

1. **File → New → STM32 Project → Board Selector → NUCLEO-F446RE.** Say *yes* to "initialize all peripherals in default mode" (this sets up USART2, the LED and the button).
2. **Clock:** In the Clock Configuration tab, set HCLK to **180 MHz** (input: HSE 8 MHz bypass from the ST-LINK). The timer clocks are then:
   - APB1 timers (TIM2, TIM3, TIM4, TIM6): **90 MHz**
   - APB2 timers (TIM1, TIM8): 180 MHz
3. **TIM3 (PWM):** Channels 1–4 → *PWM Generation CHx*.
   Prescaler = **0**, Counter Period (ARR) = **4499**.
   → 90 MHz / 4500 = **20 kHz** PWM with 4500 steps of resolution.
   *Why 20 kHz:* it's above human hearing, so the motors don't whine, and it's the MDD3A's maximum.
4. **TIM2 (left encoder):** Combined Channels → *Encoder Mode*, Encoder Mode = **TI1 and TI2** (counts all 4 edges = "×4 decoding"). Counter Period = **0xFFFFFFFF** (TIM2 is 32-bit). Input filter = 6 to reject noise spikes.
5. **TIM4 (right encoder):** same as TIM2, but Counter Period = **65535** (TIM4 is 16-bit).
6. **TIM6 (control loop):** Activated, Prescaler = **8999** (90 MHz / 9000 = 10 kHz), Counter Period = **199** → 10 kHz / 200 = **50 Hz** interrupt. Enable the TIM6 global interrupt in NVIC Settings.
7. Generate code. Put your own code only between the `/* USER CODE BEGIN */` / `/* USER CODE END */` comments, or CubeIDE will erase it the next time you regenerate.

*Why 50 Hz for the control loop:* speed is measured by counting encoder pulses per tick. A shorter tick means fewer counts per tick and a noisier speed reading (see Step 7).
50 Hz is a good starting point, and you can try 100 Hz once everything works.

---

## 4. Step-by-step bring-up

### Step 1: Blink and print
Blink the LED (PA5) and `printf` over USART2 to a serial terminal (CubeIDE's terminal, PuTTY or `screen`).
**Check:** you see the LED toggle and text arriving at 115200 baud. You'll rely on this serial output for every later step.

### Step 2: PWM on a scope or LED (motors disconnected)
Start the 4 channels with `HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_x)` and set duty with `__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_x, value)` (0–4499).
**Check:** with a scope or multimeter, 25 % / 50 % / 75 % duty reads about 0.8 / 1.65 / 2.5 V average on each pin.

### Step 3: Open-loop motor test (wheels off the ground!)
Write a `motor_set(side, cmd)` function, where `cmd` runs from −1.0 to +1.0:
- `cmd > 0`: A channel = |cmd| × 4499, B channel = 0
- `cmd < 0`: A channel = 0, B channel = |cmd| × 4499
- `cmd == 0`: both 0 (brake)

Ramp each motor from 0 → +50 % → 0 → −50 % → 0.
**Check:** both motors spin both ways. Note the **minimum duty that starts the wheel turning** (deadband), since you'll need it later.
If "forward" spins a wheel backward, swap that motor's two power wires (or flip the sign in software).
Remember the wheels face opposite directions on the robot: "forward" for the robot means one motor turns clockwise and the other counter-clockwise.

### Step 4: Encoder counts
Start encoder mode with `HAL_TIM_Encoder_Start(&htim2, TIM_CHANNEL_ALL)` (and `htim4`). Print `__HAL_TIM_GET_COUNTER()` every 100 ms.
**Check:** turning a wheel by hand forward makes the count go **up**, and backward makes it go **down**, on both sides.
If one side counts the wrong way, swap its A/B wires or set that timer's channel polarity to *Falling* in CubeMX.

### Step 5: Handling counter wrap-around
Never use the raw counter value directly. Every control tick, compute the **change** since the last tick:

```c
uint16_t now = __HAL_TIM_GET_COUNTER(&htim4);
int16_t  delta = (int16_t)(now - last);   // cast handles 65535 → 0 wrap
last = now;
```

For TIM2 use `uint32_t` / `int32_t` instead. This signed-difference trick works as long as the wheel moves less than half the counter range per tick, which is always true here.

### Step 6: Measure counts per wheel revolution (CPR)
Mark the wheel, zero the count, turn it by hand exactly **10 full turns**, read the count and divide by 10.
**Expected:** encoder PPR × 4 (×4 decoding) × gear ratio. These motors typically have an 11-PPR Hall encoder, so with ×4 decoding that's 44 counts per *motor* revolution, multiplied by the gearbox ratio.
Your measured number is what counts. Record it in the BOM, then cross-check: at 12 V with no load, the wheel should be close to 200 RPM.

### Step 7: RPM calculation
```c
rpm = (float)delta / CPR * (60.0f / DT);   // DT = 0.02 s at 50 Hz
```
Resolution: one count per tick = 60 / (CPR × DT) RPM. For example, with CPR ≈ 900 at 50 Hz that's about 3.3 RPM per count.
To smooth the reading, add a simple low-pass filter: `rpm_f = rpm_f + ALPHA * (rpm - rpm_f);` with ALPHA ≈ 0.3–0.5.
**Check:** drive open-loop at a fixed duty, print RPM, and compare with counting wheel turns over 10 s.

### Step 8: Fixed-rate control loop
Run measurement + control inside `HAL_TIM_PeriodElapsedCallback()` when `htim == &htim6`.
Keep the interrupt short: read encoders, compute RPM, run PID, set PWM. No `printf` in the interrupt.
Set a flag instead, and print from the main loop.

### Step 9: PID per motor
One independent controller per wheel. Output = motor command (−1…+1).

```c
typedef struct { float kp, ki, kd, integ, prev_err, out_min, out_max; } pid_ctrl_t;

float pid_update(pid_ctrl_t *p, float setpoint, float measured, float dt) {
    float err   = setpoint - measured;
    float deriv = (err - p->prev_err) / dt;
    p->prev_err = err;

    float out = p->kp * err + p->integ + p->kd * deriv;
    if (out > p->out_max)      out = p->out_max;
    else if (out < p->out_min) out = p->out_min;
    else                       p->integ += p->ki * err * dt;  // anti-windup: only integrate when not saturated
    return out;
}
```

*Anti-windup* stops the integral term from growing without limit while the motor is already at full power, which would otherwise cause a big overshoot afterwards.
Optional, but very effective: add **feedforward**, a base command ≈ setpoint / 200 RPM (from your open-loop measurements), so PID only corrects the leftover error.

### Step 10: Tuning and measuring performance
1. Start with Ki = Kd = 0. Raise Kp until the speed responds quickly but starts to oscillate, then back off about 30–50 %.
2. Add Ki until the steady-state error goes to ~0 within a second or two.
3. Add a small Kd only if overshoot is a problem (speed signals are noisy, so Kd is often left at 0).

**Logging:** in the main loop, print one CSV line per tick:
`t_ms,sp_L,rpm_L,cmd_L,sp_R,rpm_R,cmd_R`
Save the serial output to a file and plot it in MATLAB. For each step test (0 → 100, 0 → 50, 100 → 50) compute:

| Metric | Definition |
|---|---|
| Rise time | 10 % → 90 % of the step |
| Settling time | until speed stays within ±5 % of the setpoint |
| Overshoot | (peak − setpoint) / setpoint × 100 % |
| Steady-state error | mean error over the last second |
| Load response | dip and recovery time when a load is applied |

Put the plots and the final gains into a new `experiments/` write-up.

---

## 5. Safety checklist
- Keep **wheels off the ground** for every test until Step 10.
- Make the firmware **start with all PWM at 0**, and add a way to stop (e.g. the blue button PC13 sets all motors to 0).
- **Common ground** between the LiPo/MDD3A and the Nucleo, or nothing will behave predictably.
- Don't drain a LiPo below ~3.3 V per cell (≈ 9.9 V for 3S). A cheap LiPo voltage alarm is worth having.
- Unplug the battery when you're not testing.

## 6. Still to decide
- [ ] Confirm encoder PPR and gear ratio (Step 6 measurement)
- [ ] Wheel diameter (needed in Stage 2 for odometry)
- [ ] Final power architecture (buck → Nucleo / Pi 5)
