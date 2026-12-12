# Haptic Technology in Video Games
### Andrew Douglas

## Introduction
Video game controllers have several buttons, joysticks, and triggers that register inputs as force is applied. These inputs become electrical signals that interact with the game's code. Physical controls can also have simple mechanical functions that provide resistance or maintain equilibrium, such as a joystick returning to its original position when untouched, or a trigger providing more resistance as it is pressed. These effects are achieved through simple mechanisms such as springs. However, how can a game provide physical output? How can it communicate changes in gameplay? Usually, this output is visual feedback (updating the screen) or audio feedback (providing game audio), but haptic technology allows games to provide physical touch feedback as well.

Haptic technology creates stimuli or feedback that simulate touch, including vibrations, pressure, and forces. Devices that incorporate haptic technology increase the amount of feedback players receive and can communicate information that may not be obvious from the screen or audio alone. In video games, player inputs change the game state, and haptic feedback lets the game respond through touch. A short pulse can confirm a menu selection, while a change in resistance can indicate that a virtual object is difficult to pull or move [1]. Many on-the-market controllers such as Nintendo’s Joy-Cons, the PlayStation DualSense controllers, and VR haptic controllers utilize and advertise their innovative haptic technology, physically implemented through several means. 

There are several methods of implementing haptic feedback. Vibrations can be created through rotational movement, linear movement, or voice-coil actuators. Force-feedback devices can also apply resistance directly to a player's movement. This article explains how eccentric rotating mass (ERM), linear resonant actuator (LRA), and voice-coil technologies create vibration, how kinesthetic haptics differ from vibration, and how these technologies are used in game controllers and virtual reality (VR). 

## How Haptic Feedback Is Implemented
Haptic feedback can be divided into two broad categories. Tactile feedback stimulates the skin through vibrations or small surface movements. Kinesthetic feedback applies forces directly to muscles and joints, such as resistance against a moving finger or joystick. Most controller rumble is tactile feedback, while force-feedback joysticks and adaptive triggers add a kinesthetic component [1], [8].

### Eccentric Rotating Mass Motors
Eccentric rotating mass (ERM) motors convert electrical energy into mechanical energy by spinning an unbalanced mass around an axle. The mass is attached off-center, so as the motor rotates it creates a force that shakes the controller. This system can be created with a simple DC motor and an added mass, meaning it is relatively inexpensive and easy to implement [1]. Figure 1 shows a simplified cross-section of an ERM motor. 

<p align="center">
<img width="300" height="262" alt="Screenshot 2026-12-11 at 9 27 36 PM" src="https://github.com/user-attachments/assets/09e28de1-0435-4d10-8f17-654c693e9431" />
</p>
<p align="center">
Fig. 1. Simplified cross-sections of an ERM (left), with the off-center mass in red [1]. 
</p>

However, the movement tends to be less controlled than other actuator types. The vibration is produced only after the motor must accelerate, and it continues moving while the motor slows down. This creates a slower start-up response than many linear actuators. After the motor is switched off, the mass must decelerate before the vibration ends, so the rumble is not as sharply timed as the electrical signal. In addition, vibration strength and frequency are linked to the motor's rotational speed, so changing the intensity can also change the vibration frequency. ERM motors are therefore useful for general rumble, but they are less suitable for producing precise patterns or sharply timed effects [1].

### Linear Resonant Actuators

Linear resonant actuator (LRA) motors also convert electrical energy into mechanical energy, but they use a voice coil, a spring, and a moving mass rather than a rotating weight. The voice coil is driven by an alternating-current (AC) signal. Its magnetic field interacts with the actuator's magnetic mass, moving the mass back and forth against the spring. When the coil is driven near the spring-mass system's resonant frequency, the entire actuator vibrates along one axis. Figure 2 shows the basic arrangement of a LRA [1], [2]. 

<p align="center">
<img width="291" height="211" alt="Screenshot 2026-12-11 at 9 28 09 PM" src="https://github.com/user-attachments/assets/3ea32e83-fdbe-4bf7-83b9-a6045db92d4b" />
</p>
<p align="center">
Fig. 2. Simplified cross-sections of an LRA (right). An LRA moves a mass linearly against a spring using a voice coil [1].
</p>

Because the mass moves linearly, the vibration is more controlled than the movement of an ERM motor. An LRA can also vary vibration amplitude without changing its resonant frequency, allowing it to produce more specific patterns. Texas Instruments reports a typical response time of about 30 ms for the LRA in its comparison, compared with about 50 ms for the tested ERM motor. However, an LRA works most efficiently near its resonant frequency, so it cannot freely reproduce every vibration frequency. Resonant frequency can also shift with temperature, mounting, or component variation, and the driver must account for this [1]. 

### Voice-Coil Actuators
A voice-coil motor (VCM) is an electromagnetic actuator that produces controlled linear motion. A coil sits in a permanent magnetic field. Current through the coil interacts with this field and produces a Lorentz force, and reversing the current reverses the force direction. Because force is proportional to current, the drive signal can precisely control movement [2].

A voice coil can also be part of an LRA, but the devices are not identical. An LRA uses its coil to excite a spring-mass system near one resonant frequency, whereas a wide-band VCM can move across a wider frequency range. It can therefore create sensations from soft pulses to sharp impacts. Meta lists VCMs in Quest Touch Pro and Touch Plus controllers, with frequency control up to 500 Hz [3]. This wider control offers more detail than an ERM, but requires more advanced drive electronics [2], [3].

### Kinesthetic Force Feedback
Kinesthetic haptics apply forces directly to the user's body to simulate weight, stiffness, or resistance, rather than relying only on vibration. A force-feedback joystick, for example, pushes back against the player's hand to simulate resistance from a control surface. Such devices must generate an equal and opposite reaction force, so they are described as grounded or ungrounded [8], [9].

Grounded devices attach to a stationary base, such as a desk or floor. A force-feedback joystick uses its motor to move the handle while the fixed base supplies the reaction force. This can create strong, controlled forces, but limits movement to the device's workspace. Ungrounded devices have no fixed base and instead attach to the user's body, as with a glove or arm-mounted mechanism. They are more portable, but must generate reaction forces through other body parts or moving components, making them more difficult to design [8], [9].

<p align="center">
<img width="380" height="276" alt="Screenshot 2026-12-11 at 9 28 57 PM" src="https://github.com/user-attachments/assets/38a1d8d3-4d1d-4093-a4ef-2d0fb9cd3360" />
</p>
<p align="center">
Fig. 3. The DLR bimanual haptic device uses two robotic arms to provide haptic feedback to a user’s hands [9]. 
</p>

Figure 3 shows an MIT VR prototype that illustrates a body-grounded design. Its robotic arm mounts to the user's back and connects to a handheld controller. It simulates a virtual bowstring's tension or the impact of a tennis racket, showing how kinesthetic feedback communicates resistance and impact rather than simply vibrating [9].

## Comparison of Vibration Actuators
The three vibration-based actuator types have different strengths and limitations. Table I summarizes their typical response, precision, cost, and examples. Actual performance depends on actuator size, driver, mounting, and control settings.

TABLE I. QUALITATIVE COMPARISON OF VIBRATION ACTUATORS
<img width="632" height="376" alt="Screenshot 2026-12-11 at 9 33 42 PM" src="https://github.com/user-attachments/assets/7f677ac0-c9c4-47ce-bfab-38c38bcb448a" />

## Controllers and Video Games
Many older or lower-cost controllers use ERM motors to provide haptic feedback. Sony describes the traditional rumble in the DualShock 4 as using two small motors that spin to create a shaking sensation [6]. This type of feedback is useful for general effects, such as a collision, explosion, or driving over a rough road. However, it is difficult for a conventional ERM motor to reproduce detailed differences in texture or sharply timed pulses because its vibration frequency is tied to motor speed [1], [6]. 

The Nintendo Switch Joy-Con controllers provide a more precise example through HD Rumble. A deconstruction by iFixit identifies the Joy-Con's haptic motor as an LRA [4]. In the game 1-2-Switch, the Ball Count minigame simulates marbles rolling inside the Joy-Con. The player tilts the controller and uses the changing vibration to estimate how many marbles are inside. Nintendo describes the effect as making the marbles feel as though they are actually moving inside the controller [5]. This example shows how an LRA can produce more detailed, timed feedback than basic rumble.

The PlayStation 5 DualSense controller adds both more detailed haptic feedback and adaptive triggers. Sony describes its haptic system as using two actuators instead of the traditional spinning motors used in earlier rumble systems [6]. The adaptive triggers can also change their resistance in real time. In Astro's Playroom, for example, the player climbs a wall using the Monkey Suit. The triggers provide different levels of resistance depending on how strong each handhold is, so the player feels a lighter or stronger pull while climbing [7]. This is different from ordinary vibration: the trigger physically resists the player's finger, providing a kinesthetic sensation as well as tactile feedback.

## Virtual Reality and Wearable Devices
Virtual reality (VR) replaces the user's view of the physical surroundings with a computer-generated environment. Many VR systems use handheld controllers with vibration actuators because they can provide feedback without greatly restricting hand movement. The progression of Meta Quest controllers shows how these actuators have developed: the original Touch controllers use LRAs, while the Touch Pro and Touch Plus use VCMs that support a wider range of vibration frequencies [3]. 

More advanced VR systems also add haptic gloves, vests, or other wearable devices. Simple wearable devices may use vibration motors to indicate contact or direction. More complex gloves can apply resistance to individual fingers, creating the sensation of grasping or touching a virtual object. Despite the added depth of feedback, these systems have trade-offs in weight and price. A glove that applies meaningful force needs actuators and mechanical parts, which can add weight, restrict natural movement, or limit how long the device can be worn comfortably. Wireless communication and the need for low-latency feedback can also make the system harder to design [8].

These limitations help explain why most consumer VR setups still rely on handheld controllers for haptic feedback, while full-body or force-feedback wearables remain more specialized. Even when a wearable device can produce a convincing sensation, it must also remain comfortable, responsive, and compatible with the software being played. Haptics can improve immersion, but only when the physical hardware and the game's feedback are designed to work together [8], [9].

## Conclusion
Haptic technology gives video games another way to communicate with players by turning in-game events into physical sensations. ERM motors provide inexpensive, general rumble while LRAs offer more controlled vibration, and voice-coil motors can produce a wider range of detailed effects. Kinesthetic devices go further by applying actual resistance or force to the player's movement. Examples such as the Joy-Con's HD Rumble, the DualSense adaptive triggers, and VR haptic controllers show that haptic functionality can be popular additions to high-end video game controllers, offering players an extra way to immerse themselves . When used carefully, they provide information about the game world that visuals and audio cannot communicate in the same way. 

## References
[1] Texas Instruments, “Haptic Energy Consumption,” Application Report SLOA194A, May 2014, rev. Jan. 2022. [Online]. Available: https://www.ti.com/lit/an/sloa194a/sloa194a.pdf. Accessed: Dec. 11, 2026.
[2] B. Black, M. Lopez, and A. Morcos, “Basics of voice coil actuators,” BEI Motion Systems Company, Kimco Magnetics Division, PCIM, July 1993. [Online]. Available: https://www.acm-magnetics.com/pdfs/15-BasicsOfVCMs.pdf. Accessed: Dec. 11, 2026.
[3] Meta, “Haptics technology,” Meta Horizon OS Developers, updated May 5, 2026. [Online]. Available: https://developers.meta.com/vr/design/haptics-technology/. Accessed: Dec. 11, 2026.
[4] E. Noronha et al., “Nintendo Switch Teardown,” iFixit, Mar. 3, 2017. [Online]. Available: https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263. Accessed: Dec. 11, 2026.
[5] Nintendo Australia, “Guests react to Nintendo Switch Hands-On Premiere in Melbourne!,” Jan. 17, 2017. [Online]. Available: https://www.nintendo.com/au/news-and-articles/guests-react-to-nintendo-switch-hands-on-premiere-in-melbourne/. Accessed: Dec. 11, 2026.
[6] S. Shuman, “PS5: The Ultimate FAQ,” PlayStation.Blog, Nov. 9, 2020. [Online]. Available: https://blog.playstation.com/2020/11/09/ps5-the-ultimate-faq/. Accessed: Dec. 11, 2026.
[7] N. Doucet, “Unleash the power of the DualSense wireless controller with Astro’s Playroom,” PlayStation.Blog, Nov. 11, 2020. [Online]. Available: https://blog.playstation.com/2020/11/11/unleash-the-power-of-the-dualsense-wireless-controller-with-astros-playroom/. Accessed: Dec. 11, 2026.
[8] I. Rakkolainen, A. Farooq, J. Kangas, J. Hakulinen, J. Rantala, M. Turunen, and R. Raisamo, “Technologies for multimodal interaction in extended reality—A scoping review,” Multimodal Technol. Interact., vol. 5, no. 12, Art. no. 81, Dec. 2021, doi: 10.3390/mti5120081.
[9] A. A. Calvo, “A body-grounded kinesthetic haptic device for virtual reality,” M.S. thesis, Program in Media Arts and Sciences, Massachusetts Institute of Technology, Cambridge, MA, USA, 2017. [Online]. Available: https://hdl.handle.net/1721.1/112394. Accessed: Dec. 11, 2026.
