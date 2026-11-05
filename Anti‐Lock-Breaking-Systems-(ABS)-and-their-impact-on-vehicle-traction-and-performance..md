# Anti-Lock Braking Systems (ABS) and their impact on vehicle traction and performance. 
# By Varish Venkatesh

## Introduction
You are making your daily commute to work when suddenly the car in front of you halts in its tracks. You, in a blink of an eye slam on the brakes of your car. Unfortunately the wheels lock up and your car starts spinning violently and crashes into a nearby pole. 
Luckily due to the invention of the anti-lock braking system (ABS), this scenario is highly unlikely to happen. ABS is a safety system introduced in the late 70s that prevents wheels from locking up during braking. During the braking sequence, ABS allows the vehicle to be steerable, preventing crashes by giving drivers more control. It works by having a closed feedback loop system that takes input from sensors in the wheel to detect slippage and actively applying a hydraulic pressure to periodically let go and apply brakes to prevent slippage.
Short History
	Bosch began their production of the first electronic four wheel ABS braking system after seeing the demand of superior braking systems due to increase in engine efficiency and power allowing vehicles to operate at a faster speed. They worked together with various manufacturers of the auto industry and debuted this system in the Mercedes S Class W116 in 1978. This technology became so impactful that a bill was passed, FMVSS No. 126 (2007), that required ESC (ABS Hardware) on all new U.S. light vehicles by Sept. 1, 2011 [1]. 

<img width="365" height="255" alt="image" src="https://github.com/user-attachments/assets/30c7c170-0135-4a09-be70-8e16e1829df2" />

Fig. 1 Bosch ABS hydraulic unit and electronic control unit, 1978. Source: Robert Bosch GmbH press archive, Media-ID #3263352 [2]. Alt: "Control device of the ABS antilock braking system, 1982," Media-ID #453657 [3].

## Part 1: The Physics
Longitudinal slip λ, where v = vehicle speed, ω = wheel angular speed and R = effective tire radius. λ = 0 means free rolling; λ = 1 means a locked wheel [4]:
<img width="427" height="152" alt="image" src="https://github.com/user-attachments/assets/48e47abf-956a-4f56-9f0d-808182c943e0" />

Braking force, with F_z the normal load on the tire:

<img width="289" height="86" alt="image" src="https://github.com/user-attachments/assets/1faf6b3d-5424-4da0-9409-4417df85f5be" />


<img width="347" height="242" alt="image" src="https://github.com/user-attachments/assets/6562c2ec-e3e8-4bf9-b634-e2a981a96656" />

Fig. 2. Friction coefficient vs. longitudinal wheel slip for three road surfaces (Burckhardt model); circles mark the peak friction point λ*.

The friction curve peaks near λ ≈ 0.1–0.2 on dry asphalt, then falls toward the sliding value at lock [4], [5].
 Lateral (cornering) force is largest at zero slip and collapses as λ → 1, which is why a locked wheel cannot steer.
The peak moves with the road surface, which is modeled by the Burckhardt equation [5]:
<img width="620" height="92" alt="image" src="https://github.com/user-attachments/assets/7fefe660-9c3a-4e08-ab00-1de649dee221" />


## Part 2: The Hardware: Sensors, Controller, and Valves. 
Each of the wheels house a wheel speed sensor which can either be passive or active. The passive wheel speed sensors are purely inductive and they have a coil and magnet that produce an AC signal whose frequency and amplitude rise with speed. The main issue with this is that they are not very accurate at lower speeds. The active sensors work by using the hall-effect and produce a square wave output. This requires constant power but works even at a standstill perfectly.
Next the electronic control unit called the ECU turns the sensor into a wheel speed. This estimates the vehicle speed, slip, runs the control logic and checks for faults. This process will be explained further in the control loop section.
The last part is the hydraulic modulator which are the solenoids that have three states (build, hold, release) allowing the brakes to be applied and closed at a fast rate. 

<img width="192" height="156" alt="image" src="https://github.com/user-attachments/assets/058a1f62-9818-4adb-8bb8-8335941188be" />

Fig 3. ABS wheel-speed sensor and tone ring. Source: H. Haase, "ABS Sensor GM IMG 0557.JPG," Wikimedia Commons, 2014 [6]. Alt (clear tone-ring view): Danrok, "Suzuki GSX-S125 ABS.jpg," Wikimedia Commons, 2019 [7]. 

## Part 3: The feedback loop
The loop starts with each of the sensors measuring the wheel's speed. Then the ECU estimates vehicle speed from the fastest wheel to the slowest. The ECU then computes slip and wheel deceleration. The values are compared with thresholds or a slip target, and the ECU picks a valve state. The modulator changes brake torque and the wheel responds. The sensors read again.

<img width="622" height="233" alt="image" src="https://github.com/user-attachments/assets/54f3e6c3-2356-4ebb-b962-b8bc9c024ed8" />

Fig. 4. Closed-loop block diagram of an anti-lock braking system. Adapted from [4], [5]

## What are the main benefits/shortcomings?
The first benefit is steerability. Keeping slip low preserves lateral force, so the vehicle can be steered during emergency braking [4]. The next is stopping distance. NHTSA track tests found shorter ABS stops than ABS-disabled stops for most maneuvers and surfaces [8]. In fact these two benefits have been proven by data. NHTSA's long-term study found a near-zero net effect on fatal crashes. All crash involvements dropped about 6% for cars and 8% for light trucks and vans [9].
However, ABS does fall short in loose gravel or snow where a locked tire builds a wedge of material, so ABS can lengthen stops. ABS is also fully dependent on the health of the sensors so if this gets damaged in any way, braking could be compromised, even for the worse.

## Future tech
The same ABS and hydraulic modulator now power traction control and electronic stability control, which brake individual wheels to prevent wheelspin and skids [10]. Brake by wire and electromechanical brakes go further, replacing on/off valves with continuous torque control for finer slip tracking [5]. ABS shows how simple sensors, a fast controller and on/off valves, closed into one feedback loop, can tame a hard nonlinear problem, so a driver in a panic stop can still steer.

## References
[1] National Highway Traffic Safety Administration, "Federal motor vehicle safety standards; Electronic stability control systems; Controls and displays," Federal Register, vol. 72, no. 66, pp. 17236–17322, Apr. 6, 2007. [Online]. Available: https://www.govinfo.gov/content/pkg/FR-2007-04-06/pdf/07-1649.pdf

[2] Robert Bosch GmbH, "Bosch antilock braking system ABS hydraulic unit and ECU, 1978," Media-ID #3263352. [Online]. Available: https://www.bosch-presse.de/pressportal/de/en/bosch-antilock-braking-system-abs-hydraulic-unit-and-ecu-1978-281286.html

[3] Robert Bosch GmbH, "Control device of the ABS antilock braking system, 1982," Media-ID #453657. [Online]. Available: https://www.bosch-presse.de/pressportal/de/en/control-device-of-the-abs-antilock-braking-system-1982-60600.html

[4] R. Rajamani, Vehicle Dynamics and Control, 2nd ed. New York, NY, USA: Springer, 2012, doi: 10.1007/978-1-4614-1433-9.

[5] S. M. Savaresi and M. Tanelli, Active Braking Control Systems Design for Vehicles (Advances in Industrial Control). London, U.K.: Springer, 2010, doi: 10.1007/978-1-84996-350-3.

[6] H. Haase, "ABS Sensor GM IMG 0557.JPG," Wikimedia Commons, Jun. 2014. [Online]. Available: https://commons.wikimedia.org/wiki/File:ABS_Sensor_GM_IMG_0557.JPG

[7] Danrok, "Suzuki GSX-S125 ABS.jpg," Wikimedia Commons, Jun. 2019. [Online]. Available: https://commons.wikimedia.org/wiki/File:Suzuki_GSX-S125_ABS.jpg

[8] G. J. Forkenbrock, M. Flick, and W. R. Garrott, "NHTSA light vehicle antilock brake system research program task 4: A test track study of light vehicle ABS performance over a broad range of surfaces and maneuvers," Nat. Highway Traffic Safety Admin., Washington, DC, USA, Rep. DOT HS 808 875, Jan. 1999. [Online]. Available: https://trid.trb.org/View/502377

[9] C. J. Kahane and J. N. Dang, "The long-term effect of ABS in passenger cars and LTVs," Nat. Highway Traffic Safety Admin., Washington, DC, USA, Tech. Rep. DOT HS 811 182, Aug. 2009. [Online]. Available: https://webarchive.library.unt.edu/web/20090930185116/http://www-nrd.nhtsa.dot.gov/Pubs/811182.PDF

[10] National Highway Traffic Safety Administration, "Wheego Electric Cars, Inc.; Grant of petition for temporary exemption from the electronic stability control requirements of FMVSS No. 126," Federal Register, vol. 77, no. 155, p. 47916, Aug. 10, 2012. [Online]. Available: https://www.govinfo.gov/content/pkg/FR-2012-08-10/pdf/2012-19720.pdf