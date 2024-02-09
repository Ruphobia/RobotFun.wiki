### Objectives
1. Experiment with running LLM and other AI models on local hardware
1. Determine PC hardware requirements for running various AI models
1. Speech recognition to text output through LLM to correct meaning of speech
1. Text to speech, make speech as human as possible
1. Understand and follow basic commands via speech
1. Understand and follow basic commands via SMS text messaging
1. Function as PC workstation
1. Basic conversation using speech
1. Basic mobility
1. Advanced mobility, stair climbing
1. Pre-action 3D simulation
1. Carry heavy stuff up and down the stairs using simple voice commands
 

### Purchased Hardware

* PC - DELL Poweredge R820
* PC RAM - 768GB 12x 64GB PC3L-10600L LRDIMM
* PC CPU - 4x Intel Xeon E5-4650 v2 SR1AG 10 Cores 2.4GHz 95W LGA2011
* PC GPU - 2X Q0E21A HPE NVIDIA Tesla P100 16GB (AI GPU)
* PC GPU - PNY GeForce® GTX 1650 4GB GDDR6 VERTO Dual Fan Graphics Card (Display GPU)
* PC External GPU Setup - HP 1200W ETH ASICS Bitcoin Crypto Mining Power Supply w/ Breakout Board / Cables
* PC NVME Drive - AMPCOM M.2 M Key Nvme SSD to PCI-e 4.0 Adapter
* PC NVME Drive - SAMSUNG 970 EVO Plus SSD 2TB
* PC Sound card - Padarsey PCIe Sound Card, 5.1 Internal Sound Card
* PC USB 3 card - Inateck Power Supply USB PCIe Card Total 16 Gbps Bandwidth, USB 3.2 Gen 2, with 8 USB Ports KU8212 
* PC Liquid cooling - 19W 12v CPU Water Cooling Pump Reservoir DIY Combo
* PC Liquid cooling - 4x BXQINLENX Professional Special CPU Water Cooling Block for Intel Water Cool System Computer Black
* PC Liquid cooling - Dracaena 360mm - 28mm/1.1inch Thick Computer Radiator

### Research

**Mobility -** In an exploration of the differential steering concept, the focus was on utilizing e-skateboard trucks equipped with hub motor wheels. These motors are ingeniously integrated into the wheels themselves, ensuring a compact and efficient design. The trucks are engineered with a square feature that effectively keeps the motor side stationary, indicating their capability to support heavy loads effectively.

The hub motors identified for this application fall within the power range of 250W to 300W per motor/wheel, showcasing their robustness. They are characterized as 3-phase motors equipped with Hall effect sensors for feedback, which suggests precision in control and feedback mechanisms. It has been determined that standard 3-phase RC car electronic speed controllers (ESCs) are compatible with these motors, providing a feasible control solution.

Operating voltage for these hub motors spans from 24V to 36V, offering flexibility in power supply and system design. While skateboard trucks are traditionally designed to tilt to enable steering, this feature presents a challenge for differential steering applications. However, it's proposed that by tightening the suspension, the tilt can be significantly reduced. Further modifications, such as replacing the rubber bushings with metal spacers, could potentially eliminate the tilt entirely. Such alterations would require thorough experimentation to determine their effectiveness and impact on the steering mechanism's performance.

This investigation underscores the potential of adapting e-skateboard components for innovative uses in robotics and automated systems, particularly in the realm of differential steering mechanisms.

![dual_hub_e-skateboard_trucks](https://github.com/Ruphobia/RobotFun/assets/11181242/5d1c3ac8-eb1b-4532-a2c2-514d66af148a)



**Mobility, Stair climbing -** A fascinating stair-cleaning robot, named sTetro, was discovered, notable for its ability to ascend stairs without the use of legs, instead utilizing Mecanum wheels for mobility. This concept presents a unique approach to navigating staircases, which could potentially be adapted for home use, particularly on shallow stairs. While Mecanum wheels offer advantageous maneuverability, including the ability to move sideways, their practicality for home environments is questioned due to concerns they might damage or wear down carpeting excessively.

In an effort to refine this concept, it is proposed to experiment with a design that incorporates e-skateboard wheels, which are believed to be more suitable for typical home staircases. To address the limitations of the sTetro's design, which requires the entire front and rear of the robot to move up and down, a new approach is suggested: employing a T-shaped chassis. This design would allow only the trucks to be raised and lowered, potentially simplifying the mechanism and providing additional internal space. Such space could be invaluable for accommodating the substantial computational hardware intended for this project.

The next step in this exploration involves identifying a straightforward yet effective mechanism for the elevation and reduction of the front and rear trucks. This mechanism is crucial for navigating stairs efficiently while maintaining the robot's compact form and maximizing its internal capacity for technological components.

![stair_climbing_robot](https://github.com/Ruphobia/RobotFun/assets/11181242/05d3d4af-6c54-441c-9f83-3345653cebbe)


**Navigation, Optical flow sensor for encoders -** In exploring optical flow sensors, several cost-effective options have been identified that operate efficiently from distances as low as 80mm above the ground. This suggests these sensors are designed for aerial vehicles to enhance navigation capabilities in drones and similar devices.

The idea proposed for ground-based robotics involves implementing two optical flow sensors positioned near the center-left and right wheels. This setup is intended to capture comprehensive movement data, including linear translations in the X and Y directions as well as rotational (yaw) movements. Using two sensors allows for the measurement of movement across all three axes with the following conceptual formulas:

    Translation in X and Y Directions: Use the average outputs from both sensors, assuming they provide vector components for these directions.

    Rotation (Yaw Movement): Calculate the yaw (theta) using the difference in displacement readings from the two sensors, considering the known distance between them. The formula for calculating yaw is:

theta = arctan(delta d / L)

Where:

    delta d represents the difference in displacement readings from the two sensors.
    L is the distance between the sensors.

This method assumes the difference in displacement (delta d) correlates with the robot's rotational angle (theta), with L being the baseline distance between the sensors. The calculations for X and Y translations directly use the outputs from the sensors, which typically include displacement vectors in these planes.

By adopting a dual-sensor strategy, the robot's navigation system is significantly enhanced, providing precise tracking of its position and orientation. This approach opens the way for more complex and efficient navigation algorithms that leverage detailed movement data.

![optical_flow_sensor](https://github.com/Ruphobia/RobotFun/assets/11181242/092e8a0f-6af2-47a1-9759-c19f941b202f)

**Chassis fabrication, aluminum brazing -** Exploring the potential of aluminum brazing for projects presents an exciting opportunity to delve into a useful and versatile metal-joining technique. Brazing aluminum allows for creating strong, durable bonds between aluminum parts without melting the base metals, making it an excellent method for various applications.

After conducting some research into suitable materials for beginning this journey, the Hobart 770206 Brazing Rod has emerged as a promising starting point. These brazing rods are well-regarded for their ease of use and effectiveness in joining aluminum, offering a good balance between workability and strength in the resulting joints.

The Hobart 770206 rods are designed for use in a process that requires a lower melting point than the base aluminum materials, thereby minimizing the risk of warping or damaging the parts being joined. This feature is particularly beneficial for hobbyists and professionals alike, as it allows for precise control over the brazing process, ensuring high-quality finishes and strong bonds.

Embarking on aluminum brazing with Hobart 770206 Brazing Rods could serve as a foundational step towards mastering this metal-joining technique. It opens up possibilities for creative and structural projects, from crafting custom parts to repairing aluminum items. The ability to braze aluminum effectively not only expands one's metalworking skills but also enhances the versatility of projects one can undertake.

**USB to RC Servo PWM Controller -** Having done this like 10 million times; instead of building / programming a pwm controller, lets just buy one.  This one looks good: https://www.amazon.com/Tester-Controller-Over-Current-Protection-Channel/dp/B0CL48P63M, 32 channels.  

![61obSVmgjDL _AC_SL1200_](https://github.com/Ruphobia/RobotFun/assets/11181242/e9dfe27a-63f0-4366-a958-f11460f920c8)


