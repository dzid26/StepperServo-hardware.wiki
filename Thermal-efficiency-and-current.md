### Current per phase and power:
Combined current relates to a 45° torque vector in FOC (both phases energized). Each phase is commanded `sqrt(2)/2*target_mA` from trig `sin(45°)`. Since power is related to the square of that, each phase dissipates exactly half of the power compared to if the same target was commanded at 0° (single phase energized). (`(sqrt(2)/2*target_mA)^2*Rdson = 0.5(target_mA^2)*Rdson`) Because of that, the overall total power draw is the same at 45° electrical angle (even though the total current is higher), but for an individual chip, the power is half - as it's divided across two chips. 

### RMS current and power:
The situation is even better. Having single phases energized continuously is rare - only when the motor is **hard** locked. Any motor movement and phase current will switch from one phase to another following FOC's sinusoidal waveform. The DC equivalent of alternated sinusoidal current is called RMS and is expressed by `sqrt(2)/2*target_mA` RMS. So the same kind of half-power advantage as above but now also applies to a single phase over time. 

_*** The whole point of RMS is to allow power calculation as if we were dealing with DC. ***_

### Combined RMS power
When a motor is rotating not one but both phases experience a sinusoidal current waveform. From motor control fundamentals and/or FOC we also know they have shifted by 90° or in other words we have sin and cos waveform. Note, `sinx+cosx = sqrt(2)*sin(x+phi)`  So the total RMS current consumption for both phases is `(sqrt(2)/2*target_mA) * sqrt(2)`, which by simple multiplication cancels out to just `target_mA`.  This allows us to say that the controller is rated 3.3A combined RMS current or simply 3.3A. 


### To summarize, 
- A4950 driver will reach the highest temperature if the single phase is energized and the motor is stationary. If both phases are energized (45° electrical angle), or if the motor is rotating, half of the power is generated in each chip on average and it is dissipated easier and so the temperature will be lower. 
- conversely, the motor (both windings as a heat source) and PCB (both drivers as a heat source) heat up the most if _**both**_ phases are energized and the motor is stationary. It heats up less when the motor is rotating or the single phase is energized.

Current:
| Scenario| Single phase current| Combined current|
|----------|----------|----------|
| Standstill 0°| `target_mA` | `target_mA`|
| Standstill 45°| `0.7*target_mA`| `1.4*target_mA`|
| Rotating | `0.7*target_mA` RMS| `target_mA` RMS|

Power:
| Scenario| Single phase power| Total power|
|----------|----------|----------|
| Standstill 0°| `target_mA^2*R` | `target_mA^2*R`|
| Standstill 45°| `0.5*target_mA^2*R`| `target_mA^2*R`|
| Rotating | `0.5*target_mA^2*R`| `target_mA^2*R`|

Replace R with Rmotor (about 3ohm) or Rdson (up to 1ohm) to estimate motor or chip power dissipation.

_Note, at higher speeds, the actual current will be even lower than the target due to [BEMF](https://en.wikipedia.org/wiki/Counter-electromotive_force)._

### Overtemperature protection
A4950 Hardware overtemperature protection kicks in at 150°C after:
| Rev      | 1 phase @ 3.3A | 2 phases combined @ 4.65Amp |
|----------|----------|----------|
| v0.1  no thermal paste |  3-5s | 30s |
| v0.2 not screwed to motor    | 7 (@36°C) -13s(@25°C) | 24 |
| v0.2 screwed to motor (case on) no thermal paste   |>3min - Test stopped at 50°C ChipTemp|>3min - Test stopped at 55°C ChipTemp|

Thus V0.2 doesn't necessarily need thermal paste. Peak current is not limited by the chip dissipation but by PCB to the motor to air dissipation. That means that peak current doesn't have to be limited as long as the PCB temperature is below 55°C ChipTemp. These are conservative and probably higher temperatures can be reached, TBD. 

Thermal photo of PCB v0.1

<img src="https://github.com/dzid26/StepperServoCAN/assets/841061/44532af2-7abd-4e6a-b07f-a00ff30f0a81" alt="thermal image" width="300" />


