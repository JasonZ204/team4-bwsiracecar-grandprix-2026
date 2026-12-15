# Team 4 - BWSI RACECAR 2026
 
I spent the summer of 2026 at the MIT Beaver Works Summer Institute (BWSI), where my team of four wrote code to drive a 1/10-scale autonomous car. By the end we had swept every major award: **Grand Prix, Time Trial, and Quest Log**, becoming the first team in BWSI RACECAR history to win all three awards in one year.
 
## The Awards
 
- **Grand Prix:** 1st of 15 teams, with competitors from around the world, including Japan, Greece, and Canada
- **Time Trial:** 1st among 9 BWSI teams, with a course record of **59 seconds**
- **Quest Log:** most CC coins of any team (**40**)
 
## The Team
 
Paul Sopin, Andrew Pan, Jason Ma, and me (Jason Zeng). Everyone helped write the gap follower that drove the car.
 
## How the Car Drives
 
The winning code, `KISS.py`, is deliberately tiny: 95 lines, one lidar sweep per frame, no camera and no AHRS. We built a much fancier version for the integration challenges, then ran the simple one in the race because every extra subsystem is one more thing that can fail on the run that counts.
 
Every frame, the car:
 
1. Scans from -60° to +70° and marks which directions are open
2. Ignores any opening too narrow to be real
3. Picks the best gap, and when two are close in size, commits to the rightmost one instead of splitting the difference and clipping the divider
4. Steers toward the middle of that gap
5. Sets its speed from how much open space is on the left and right, so it's fast on straights and slower in tight spots
 
If the lidar returns an empty scan, the car goes full speed instead of stopping, since on this course a dropped frame should mean keep going.
 
We picked the gap follower over midline tracking and EATS using a decision matrix (33 vs. 21 and 32).
 
## Tuning Constants
 
| Constant | What it does |
|---|---|
| `OPEN_THRESHOLD` | how far away still counts as open space |
| `MIN_GAP_WIDTH` | narrowest gap (in degrees) the car will aim for |
| `TIE_RATIO` | how close in size two gaps must be to count as a tie |
| `GAP_TURN_KP` | how hard the car turns toward the gap |
| `SPEED_KP` | how much open space is converted into speed |
| `MIN_SPEED` / `MAX_SPEED` | the speed range |
 
## Try It
 
This code needs the BWSI `racecar_core` and `racecar_utils` libraries, so run it from inside your racecar folder:
 
```bash
git clone https://github.com/YOUR-USERNAME/team4-bwsiracecar-grandprix
cd team4-bwsiracecar-grandprix
 
racecar sim KISS.py
```
 
## Credits
 
Built with Paul Sopin, Andrew Pan, and Jason Ma at BWSI 2026.
 
Thanks to all of the BWSI Staff, Chris, and TAs for making everything happen.
 
## License
 
 This project is licensed under [MIT License](LICENSE).
