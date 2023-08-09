[v0.1](https://github.com/dzid26/StepperServo-hardware/releases/tag/PCB%232) PCB thermal shot

<img src="https://github.com/dzid26/StepperServoCAN/assets/841061/44532af2-7abd-4e6a-b07f-a00ff30f0a81" alt="thermal image" width="300" />

## Current protection
A4950 Hardware overcurrent protection kicks in after:
| Rev      | 1 phase 3.3A | 2 phases 3.3Amp combined |
|----------|----------|----------|
| v0.1  no thermal paste |  3-5s | 30s |
| v0.2 not screwed to motor    | 7 (@36C) -13s(@25C) | 24 |
| v0.2 screwed to motor (case on) no thermal paste   | INF (as long ChipTemp less than 55C ) | INF  |

V0.2 doesn't necessarily need thermal paste. Peak current is not limited by the chip dissipation but by PCB to the motor to air dissipation. That means that peak current doesn't have to be limited as long as the PCB temperature is below 55C ChipTemp. This is conservative - I need to fix the thermal camera to get a better understanding. 

### Note1:
Combined current relates to 45deg torque vector in FOC (both phases energized). Each phase is commanded sqrt(2)/2*target_mA from sin(45deg) or Pythagoras. Since power is related to the square of that, each phase dissipates exactly half of the power compared to as if the same target was commanded at 0deg (single phase energized). Because of that current consumption is higher at 45deg, but power is not and it is spread across two phases. 

### Note2:
The situation is even better. Having single phases energized continuously is rare - only when the motor is locked hard. Any motor movement and phase current will switch form one phase to another following a sinusoidal waveform. When we have sine wave, the DC equivalent of that is sqrt(2)/2*target_mA RMS for the single phase. And the same half-power advantage from the first Note1 that was for both phases of energization now starts to apply to a single phase but over time instead of spatially.  

To summarize, the biggest hit the driver takes if the single phase is energized and the motor is stationary. Then If both phases are energized (45deg electrical angle), or if the motor is rotating, half of the power is generated in each chip.

Btw, the total RMS current consumption for both phases phase shifted by 90deg is (sqrt(2)/2*target_mA) / sqrt(2)*2 = target_mA. This is nice because I can say the board is rated 3.3A combined RMS or simply 3.3A - the same value as an individual phase driver max current. 