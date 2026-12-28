# Mechanical Design

The chassis and limb assembly were designed in Fusion 360.

## Chassis Assembly

The chassis brings the electronics, power system, sensors, and hip motors together in a compact enclosure. It consists of a base, front panel, and removable cover, with acrylic used alongside printed components.

The base provides the structural foundation, while the front panel presents the sensing hardware and display. Openings around the body accommodate components and connections, and the limb assemblies extend from the sides.

![Chassis and limb assembly](../media/images/cad/chassis/assembly.png)

## Base

The base forms the floor and lower walls of the chassis. Raised mounting posts support the internal stack-up and provide attachment points for components above the floor.

The side walls include openings for the hip assemblies and other components, plus elongated cutouts for access and routing. The underside has additional openings and a recessed area that uses the space below the internal assembly.

| Interior | Underside |
|---|---|
| ![Chassis base interior](../media/images/cad/chassis/base_plate.png) | ![Chassis base underside](../media/images/cad/chassis/base_plate2.png) |

## Front Panel

![Chassis front panel](../media/images/cad/chassis/front_panel.png)

The front panel closes the front of the chassis and brings the sensing and display interfaces together. It provides openings for the perception shield PCB and its sensors, the camera, and the OLED screen.

The camera sits above the sensor openings, with the display below. This arrangement faces the sensing hardware forward while keeping the electronics within the chassis.

## Cover

![Chassis cover](../media/images/cad/chassis/cover.png)

The cover wraps over the top of the chassis and extends down at the sides. It snaps into place magnetically, allowing electronics and wiring to remain accessible without permanently enclosing them.

Long slots across the top and openings in the sides provide ventilation. Raised features along the top are integrated into the cover shape.

## Leg Assembly

Each side of the robot has an articulated limb made up of an arm at the hip and a leg extending toward the wheel. The hip servo drives the arm, while the joint between the arm and leg allows the limb to change position.

## Hip Arm

![Hip arm](../media/images/cad/limbs/arm.png)

The arm links the hip servo to the leg. The round motor-side end has mounting holes for servo attachment, and the forked opposite end provides a joint for the leg.

The recessed section along the arm removes material between the two ends. Its compact shape keeps the connection close to the chassis side while leaving the leg free to articulate.

## Leg

![Leg](../media/images/cad/limbs/leg.png)

The leg extends from the arm toward the wheel assembly. One end connects at the arm joint, while the opposite end provides mounting features for the wheel hardware.

A long central slot removes material from the link, and the rounded ends leave space around the mounting holes. Together with the driven hip arm, the leg supports the robot's hybrid legged-wheeled locomotion.
