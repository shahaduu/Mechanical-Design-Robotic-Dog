# Mechanical Design – Robotic Dog

## 1. Body and Chassis

The robot is designed as a simple quadruped, similar to a dog. The chassis consists of a rectangular body that supports the mechanical and electronic components. The design is lightweight and provides a balanced structure to support stable movement.

---

## 2. Leg Design

The robot has four identical legs. Each leg is connected to the body through one rotating joint. This joint allows the leg to move forward and backward. The simple leg structure makes the robot easier to build, control, and maintain.

---

## 3. Joints and Degrees of Freedom (DOF)

The robot has a total of **4 joints**, with one joint assigned to each leg.

* **Total Joints:** 4
* **Total Degrees of Freedom (DOF):** 4

Each joint provides one rotational degree of freedom. This allows the robot to perform basic walking movements.

---

## 4. Motor Selection

Servo motors are selected for the robot because they provide:

* Accurate position control.
* Sufficient torque for a small quadruped robot.
* Easy control using Arduino or ESP32.
* Simple integration with educational robotics projects.

---

## 5. Initial Torque Calculation

The following assumptions are used for the initial torque calculation:

* **Load on one leg:** 1 kg
* **Distance from the joint to the foot:** 0.2 m

First, the force is calculated using:

**F = m × g**

**F = 1 × 9.81 = 9.81 N**

The required torque is then calculated using:

**τ = F × r**

**τ = 9.81 × 0.2 = 1.96 N·m**

Therefore, each joint should use a servo motor capable of producing at least **2 N·m of torque**.

---

## 6. Stability and Center of Gravity

The following design considerations are used to improve the robot's stability:

* The four legs are positioned symmetrically around the body.
* The battery and controller are placed near the center of the chassis.
* A low center of gravity is maintained to reduce the risk of tipping during movement.

---

## 7. Proposed Walking Method

The robot uses an **Alternating Gait**. The proposed walking sequence is:

1. Front Right Leg
2. Rear Left Leg
3. Front Left Leg
4. Rear Right Leg

This walking pattern helps maintain balance by keeping multiple legs in contact with the ground during movement.

---

## 8. Expected Mechanical Problems

Several mechanical challenges may occur during operation:

* The leg joints may experience stress during continuous movement.
* Higher-torque servo motors may be required if the robot's weight increases.
* The robot may become unstable on uneven surfaces.
* Joint friction may reduce movement efficiency over time.
* The connections between the legs and the body may require additional reinforcement.

### Future Improvements

Possible improvements to the mechanical design include:

* Adding knee joints to provide greater leg flexibility.
* Using bearings to reduce friction.
* Strengthening the leg-to-body connections.
* Improving weight distribution to increase stability.
