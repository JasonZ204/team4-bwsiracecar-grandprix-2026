README
 · MD
# Team 4 - BWSI RACECAR 2026
 
I spent the summer of 2026 at the MIT Beaver Works Summer Institute (BWSI), where my team of four wrote code to drive a 1/10-scale autonomous car. By the end we had swept every major award: **Grand Prix, Time Trial, and Quest Log**, becoming the first team in BWSI RACECAR history to win all three awards in one year.
 
## The Awards
 
-  **Grand Prix:** 1st of 15 teams, with competitors from around the world, including Japan, Greece, and Canada
-  **Time Trial:** 1st among 9 BWSI teams, with a course record of **59 seconds**
-  **Quest Log:** most CC coins of any team (**40**)
 
## The Team
 
Paul Sopin, Andrew Pan, Jason Ma, and me (Jason Zeng). Everyone helped write the gap follower that drove the car. Beyond that, we split up the extras:
 
- **Paul:** AR tag detection, green light start, and the elevator STOP/GO sign reader running on a Coral TPU
- **Andrew:** the dot matrix display
- **Jason Ma:** the AHRS, which tracks heading and keeps the car from sliding
- **Me:** telemetry and the live debug HUD
 
## How the Car Drives
 
The winning code, `KISS.py`, is deliberately tiny: 95 lines, one lidar sweep per frame, no camera and no AHRS. We built a much fancier version for the integration challenges, then ran the simple one in the race because every extra subsystem is one more thing that can fail on the run that counts.
 
Every frame, the car:
 
1. Scans from -60° to +70° and marks which directions are open
2. Ignores any opening too narrow to be real
3. Picks the best gap, and when two are close in size, commits to the rightmost one instead of splitting the difference and clipping the divider
4. Steers toward the middle of that gap
5. Sets its speed from how much open space is on the left and right, so it's fast on straights and slower in tight spots
 
We picked the gap follower over midline tracking and EATS using a decision matrix (33 vs. 21 and 32).
 
## The Fancier Build
 
For the integration challenges we added:
 
- A green light detector that holds the car at the line until the race starts
- An AHRS with gyro calibration, a compass filter, and a traction limiter that cuts speed when the car starts to slip
- AR tag 0 to signal that the elevator is coming up on the left
- A Coral TPU model that reads the elevator's GO or STOP sign live
- A dot matrix display showing the car's state and heading
 
If the compass cuts out, the AHRS falls back to gyro-only and the car keeps going.
 
## My Part: Seeing What the Car Was Thinking
 
When a car is moving fast, it's hard to tell why it made a bad turn. So I built the tools to show us.
 
I chose a live graph of error over time as our telemetry system. I considered recording full lidar and camera data to rebuild runs offline, but we didn't have time, and it would have slowed the car while it ran.
 
- `telemetry.py` logs gap angle, wall distances, steering angle, speed, heading, turn rate, and gap mode to the built-in `rc.telemetry`, and the graph shows up when a run ends
- `draw_hud()` prints a live readout in the console: target angle, steering angle, speed, and a bar showing where the controller is pointing
- Gap mode is logged as a number, so you can line it up with steering on the graph and check whether an AR tag changed the car's behavior when it should have
 
## Try It
 
```bash
# from inside your racecar folder
git clone https://github.com/YOUR-USERNAME/team4-bwsiracecar-grandprix
cd team4-bwsiracecar-grandprix
 
# the code that won the Grand Prix
racecar sim grand_prix/final_gapfollower/KISS.py
 
# the full build with AHRS, AR tag, elevator, and telemetry
racecar sim grand_prix/integration-challenges/grand_prix_AHRS.py
```
 
On the full build, leave the car untouched for the first 2 seconds so the gyro can calibrate.
 
## Where Things Are
 
- `grand_prix/final_gapfollower/` has the 95-line winning run
- `grand_prix/integration-challenges/` has the full build: AHRS, compass, AR tags, elevator signs, and telemetry
- `documentation/` has our full write-up, decision matrices, and tuning notes
 
## Credits
 
Built with Paul Sopin, Andrew Pan, and Jason Ma at BWSI 2026.

Thanks to all of the BWSI Staff, Chris, and TAs for making it everything happen.
