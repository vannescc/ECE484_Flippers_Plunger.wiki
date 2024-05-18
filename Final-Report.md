## Flippers and Plunger

### Flippers

The flippers were designed to be driven with a solenoid actuator. Ultimately, the solenoids were not quite powerful enough to play the game, but otherwise the flippers were functional. The solenoids were all wired in parallel with each other and in series with a button for each.

![](https://github.com/vannescc/ECE484_Flippers_Plunger/blob/main/Solenoid%20circuit.png)

The flippers and plunger were not designed to be connected to a microcontroller and are purely analog with no logic. As such, there is no source code for this individual portion.

### What Went Wrong

The solenoids that I sourced were 5 newton solenoids. According to my calculations we required 2 newtons of force to launch the balls. I neglected that there would be significant frictional forces and the force from the rubber bands to spring load the flippers. I also did not account for the geometry of the flippers altering the launch velocity of the balls, and that the ball would need non-zero velocity at the top of the play field. I had assumed that these forces would not account for more than double of the theoretical ideal required force, but that may have been a naive assumption.

Additionally, using solenoids means that the user cannot control the ball with the flippers outside of launching them. This is because solenoid actuators do not allow for continuous actuation i.e. it can only work in short bursts. This is fine for launching a ball, but is not conducive to optimal play.

![](https://github.com/vannescc/ECE484_Flippers_Plunger/blob/main/Solenoid%20wiring.JPG)
