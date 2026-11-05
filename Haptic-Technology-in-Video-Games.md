# Introduction

Video game controllers have several buttons, joysticks, and triggers which read your inputs as you apply force to them. These inputs become electrical signals that interact with the game’s code. Physical controls can have simple mechanical functions that provide resistance or maintain equilibrium, such as a joystick returning to its original position when untouched, or a trigger providing more resistance the harder you press. These are achieved through simple mechanisms such as springs. However, how can the game provide physical output? How can the game communicate changes in gameplay? Usually, this is just visual feedback (updating the screen), or audio feedback (providing game audio), but with haptic technology, games can provide physical touch feedback as well. 

Haptic technology is focused on creating stimuli or feedback for users by performing small vibrations or motions that simulate touch. Devices incorporate haptic technology increase the amount of feedback that users receive, and overall increase the amount of information they can extract at any moment. [In video games, interactive experience, inputs affect game, how does game respond?] 

There are several methods of implementing haptic feedback. Vibrations can be created through rotational movement, linear movement, or voice coils. Additionally, there are a few different types of haptic devices, two of which are used in video games. The first is devices you can hold, such as game controllers, and the second is devices you wear, such as gloves, vests, or headsets. Wearable devices are mainly used in virtual reality applications, while handheld devices have a broader scope of use.

# How is haptic feedback implemented? (ERM, LRA, Voice Coils, Kinesthetic)

Eccentric Rotation Mass (ERM) motors convert electrical energy into mechanical energy by spinning an unbalanced mass around an axle. This system can be created with a simple DC motor and a mass, meaning it can be easily implemented. However, the movement can be violent and uncontrolled, and it is not easy to change the intensity without altering the physical components. Additionally, they can have slower startup and ending speeds, as you must accelerate and decelerate the mass to/from the desired rotational velocity. 

Linear Resonant Actuator (LRA) motors similarly convert electrical energy into mechanical energy, but make use of voice coils. The key piece of technology in these components is the resonant actuator. The internal components are stacked vertically, with the voice coil at the bottom, a spring at the top, and a mass in between. By driving the voice coil at the resonant frequency of the spring, the entire apparatus will vibrate. Because the entire system is encased in a cylindrical shell, it can only vibrate in one direction, creating controlled movement. [requires AC motor] 

Additionally, voice coils may be used in isolation to create precise vibration feedback. Voice coils are coils of wire that get vibrated by changes in a magnetic field, and therefore by alternating or inverting the magnetic field at certain frequencies, you can precisely control the frequency of vibration in a voice coil. These can be used for 

[pros/cons of each]

Kinesthetic haptic technology bypasses any motion by applying forces directly to the user’s body. However, it comes with some limitations that make it unreasonable for casual gaming use. In order to apply forces to the user, the device can be grounded or ungrounded. Grounded devices apply force to the user… this can be thought of as “pushing” off the grounded surface to “push” against the user. Ungrounded devices use various methods, such as gyroscopes, to apply changes in force against mechanisms that resist force change. 

# Types of devices / connection to video games

## Controllers

Most older or cheaper controllers use ERM motors to provide haptic feedback, as they are cheap and simple. However, due to their high latency and lack of precise movement, they are better for general rumble: like simulating driving a car down a bumpy road, or experiencing an earthquake. 

Many newer controllers provide high-precision haptics by using LRA motors, with a key functionality being the extremely low latency. This means players can feel a response exactly when they need to… Although, this can be expensive, so it is only seen in higher-end controllers… [talk about Joy-Con Rumble, Dualshock] 

[talk about, example of voice coils] 

## Virtual Reality

As for virtual reality, most commercial VR setups focus on being as lightweight and frictionless as possible, as consumer VR can have some difficult hurdles to jump over for varying degrees of return, when compared to regular video games. Despite this, many virtual reality hobbyists create their own virtual reality rigs which utilize haptics to enhance their immersion. 






# Sources (to be properly cited)

https://www.britannica.com/technology/haptic-technology#ref412652
https://smmagnetics.com/blogs/news/intro-to-vibratory-haptic-motors-how-they-work-common-uses
https://www.ti.com/document-viewer/lit/html/SSZTAP9
https://www.iqsdirectory.com/articles/electric-coil/voice-coils.html
https://gadgethyper.com/blogs/news/controller-rumble-motors-erm-lra-voice-coil-explained
https://dspace.mit.edu/entities/publication/3e197f94-84e6-434c-bc94-7decf22684f7
