# Lead Rush

Lead Rush is a first-person shooter (FPS) game built for user studies on frame rate, frame time spikes and gameplay interruptions. The game runs at frame rates up to 1500 f/s and logs player and game events with timestamps. Rounds and conditions are set through configuration files, which keeps study setup simple.

## Gameplay

The player eliminates as many enemies as possible before being eliminated. One enemy is active at a time and charges at the player from preset spawn points, and each enemy takes 5 shots to kill. Contact with an enemy kills the player, who respawns at once while the enemies reset.

Yellow bars flash to show the direction and proximity of the enemy, and distinct sounds mark hits and kills. A session has several rounds, each with its own frame rate and spike settings. After every round, the player rates the round for Quality of Experience (QoE).

## Frame Time Spikes

Lead Rush times each pass of the main loop. When a spike is due and the loop finishes early, the game runs a busy loop for the rest of the spike duration. Spikes can be tied to a weapon reload, to mouse speed above a threshold, or to aiming near an enemy, and the mouse and aim triggers each have a cooldown. The configuration files also have a switch for spikes on enemy spawn.

## Demo, Docs and Data

- [Lead Rush dev demos (YouTube playlist)](https://youtu.be/EdAh_PRoJXg?si=DN55bJwyah-BBgVH)
- [Lead Rush gameplay video (YouTube)](https://youtu.be/YOxMcQbLEcI)
- [Log system and configuration docs (Google Doc)](https://docs.google.com/document/d/15LuFogEgv7Oa9zzsT2A_U-TKY9eGEhcx7yjS035GDqI/edit?usp=sharing)
- [Frame time spike dataset from the QoMEX 2025 study](https://tinyurl.com/FTLeadRush)

## How to Install

1. Download one of the releases.
2. Run `LeadRush.exe`.

---

## Research Using Lead Rush

Lead Rush has been used in 5 peer-reviewed papers and 2 student project reports so far. The studies below are listed from oldest to newest. If Lead Rush is used in other work, please open an issue so the list can be updated.

### Peer-Reviewed Papers

#### Pushing the Limits? Frame Rate Benefits to Players for up to 500 Hz in First Person Shooter Games

S. S. Tokey, B. Boudaoud, J. Kim, J. Spjut, and M. Claypool. *ACM Workshop on Network and Operating System Support for Digital Audio and Video (NOSSDAV)*, Stellenbosch, South Africa, 2025. [Paper page](https://web.cs.wpi.edu/~claypool/papers/fps-500-25/) | [DOI](https://doi.org/10.1145/3712678.3721877)

Lead Rush ran each round at a fixed frame rate, with 12 rates from 7 f/s to 500 f/s. The 44 participants played each rate twice in 1 minute rounds, ordered by a Latin square, after 2 practice rounds. The game logged score, accuracy and mouse movement, and players rated smoothness from 1 to 5 after each round.

The study used a 500 Hz display, and a variant of the game with a color-changing box on mouse click was used to measure latency. Player performance rose sharply from 7 f/s and leveled off at about 90 f/s. Smoothness ratings kept a slight upward trend up to 500 f/s.

#### Timing Matters: The Impact of Event-Specific Frametime Spikes in First-Person Shooter Games

S. S. Tokey, B. Boudaoud, J. Kim, J. Spjut, and M. Claypool. *International Conference on Quality of Multimedia Experience (QoMEX)*, Madrid, Spain, 2025. [Paper page](http://www.cs.wpi.edu/~claypool/papers/frame-stutter-qomex-25/)

Lead Rush ran at a steady 500 f/s and added frame time spikes during 3 game events, which were weapon reload, fast mouse movement and on-target aiming. Spike magnitudes were 75 ms, 225 ms and 675 ms, with 0 ms as the baseline. The 38 participants played 20 rounds of about 1 minute each, then rated smoothness from 1 to 5 and marked the round as acceptable or not.

Spikes during aiming lowered accuracy and score at 225 ms and 675 ms. Spikes during reloads and mouse movement did not change performance but still lowered QoE. Separate QoE models for each event fit the data better than one combined model.

#### Lead Rush: A First-Person Shooter for User Studies and Understanding Effects of Frame Time Spikes

S. S. Tokey, B. Boudaoud, J. Kim, J. Spjut, P. Xenopoulos, and M. Claypool. *International Conference on Quality of Multimedia Experience (QoMEX)*, Madrid, Spain, 2025. [Paper page](http://www.cs.wpi.edu/~claypool/papers/lead-rush-qomex-25/) | [IEEE Xplore](https://ieeexplore.ieee.org/document/11219931/)

This paper describes the game itself, including the spike mechanism, the configuration files and the log system. The paper also releases a dataset from the 38 participant spike study. The dataset has one folder per participant, each with the player, round and enemy logs and a reaction time result.

#### Impact of Graphical Fidelity and Frame-Time Stutter in a First-Person Shooter Game

S. S. Tokey, B. Boudaoud, J. Kim, J. Spjut, P. Xenopoulos, and M. Claypool. *Proceedings of the ACM on Computer Graphics and Interactive Techniques* 9(1), presented at the *ACM SIGGRAPH Symposium on Interactive 3D Graphics and Games (i3D)*, San Francisco, CA, USA, 2026. [Paper page](http://www.cs.wpi.edu/~claypool/papers/frame-stutter-graphics-i3d-26/) | [DOI](https://doi.org/10.1145/3804493)

Lead Rush was upgraded to Unity 6 and moved to the High Definition Render Pipeline (HDRP) for this study. Graphics quality was varied through 3 toggle groups for textures, visual effects and lighting. Frame time spikes of 0 ms, 225 ms or 675 ms were added during aiming.

The 21 participants played every combination of graphics setting and spike magnitude, and rated visual quality and smoothness after each round. Graphics quality mostly changed the visual quality ratings, and spikes mostly lowered the smoothness ratings. Score and accuracy fell with larger spikes but stayed about the same across graphics settings.

#### Effects of Frame Rates up to 500 Hz on First Person Shooter Game Players

S. S. Tokey, B. Boudaoud, J. Kim, J. Spjut, and M. Claypool. *ACM Transactions on Multimedia Computing, Communications and Applications (TOMM)*, 2026. [Paper page](https://web.cs.wpi.edu/~claypool/papers/fps-500-tomm-26/) | [DOI](https://doi.org/10.1145/3837059)

This journal article extends the NOSSDAV 2025 paper with more analysis of the same 44 participant Lead Rush study. The added analysis covers player behavior, such as mouse movement, aiming down sights and tactical reloads. The article also compares the Lead Rush results with earlier frame rate studies on other game tasks, and the performance trends agree over the range from 7 f/s to 90 f/s.

### Student Projects

#### Plant the Spike: How Frame Spikes Affect Player Experience and Performance in First-Person Shooter Games

C. McCoy, J. Santoro, and S. T. Sunku. Interactive Qualifying Project, Worcester Polytechnic Institute, Spring 2025. Advisor M. Claypool. [Project page](https://web.cs.wpi.edu/~claypool/iqp/spike-qoe-25/)

Lead Rush triggered frame time spikes on aiming, reloading and rapid mouse movement, with magnitudes of 75 ms, 225 ms and 675 ms and a control with no spike. The study had 40 participants, with 38 left after data cleaning, who played 20 rounds of 60 seconds each. Spikes during aiming had the largest effect on score, accuracy and QoE, and reload spikes had the smallest.

#### Evaluating Quality of Experience Factors in Cloud Gaming through a First Person Shooter Game

Q. Budnick, E. Gray, and S. Peacock. Interactive Qualifying Project, Worcester Polytechnic Institute, Spring 2025. Advisor M. Claypool. [Project page](https://web.cs.wpi.edu/~claypool/iqp/cloud-qoe-25/)

This project used Lead Rush as the game in a cloud streaming setup, with Sunshine as the host and Moonlight as the client. The team added a QR code to each frame to compute PSNR, and a box that turns white on a mouse click to measure delay. The 31 participants played 27 rounds of 45 seconds each, covering every combination of 3 levels of bitrate, latency and jitter.

Latency and jitter both lowered QoE, with the sharpest drop in QoE between 0 ms and 50 ms of added latency. Bitrate lowered QoE only at the lowest level of 256 Kbps.

### How to Cite

If Lead Rush is used in a study, please cite the QoMEX 2025 paper.

```bibtex
@inproceedings{tokey2025leadrush,
  author    = {Samin Shahriar Tokey and Ben Boudaoud and Joohwan Kim and Josef Spjut and Peter Xenopoulos and Mark Claypool},
  title     = {Lead Rush: A First-Person Shooter for User Studies and Understanding Effects of Frame Time Spikes},
  booktitle = {Proceedings of the 17th International Conference on Quality of Multimedia Experience (QoMEX)},
  address   = {Madrid, Spain},
  year      = {2025}
}
```

---

## Configuration Files

All configuration files are in `Data/Configs/`. They control the study setup, the conditions for each round and the session tracking.

### 1. `GlobalConfig.csv`

This file sets the parameters that stay fixed for the whole session.

| Column                     | Type  | Units/Values       | Description                    |
|----------------------------|-------|--------------------|--------------------------------|
| roundDuration              | float | seconds            | Length of each round           |
| isFTStudy                  | bool  | TRUE/FALSE         | Fixed-timing study             |
| aimSpikeDelay              | float | ms                 | Delay for aim spikes           |
| mouseSpikeDelay            | float | ms                 | Delay for mouse spikes         |
| mouseSpikeDegreeOfMovement | float | degrees            | Mouse spike movement threshold |
| enemySpeedGlobal           | float | Unity units/second | Enemy movement speed           |
| enemyHealthGlobal          | float | (unitless)         | Enemy health value             |
| reticleSizeMultiplier      | float | (multiplier)       | Reticle scaling                |
| onHitScore                 | int   | points             | Points for a hit               |
| onMissScore                | int   | points             | Points for a miss              |
| onKillScore                | int   | points             | Points for a kill              |
| onDeathScore               | int   | points             | Points for a death             |

### 2. `SessionID.csv`

This file holds one integer that tracks which row of the round configuration is used for the current session. The value increments by itself after each session.

### 3. `RoundConfig.csv` and `LatinMap.csv`

These two files set the condition for each round. Each row of `RoundConfig.csv` is a sequence of integer indices, with one row per session, arranged as a Latin square. Each index points to a row in `LatinMap.csv`, which defines one round condition.

| Column                   | Type  | Units/Values | Description                  |
|--------------------------|-------|--------------|------------------------------|
| roundFPS                 | float | f/s          | Target frame rate            |
| spikeMagnitude           | float | ms           | Simulated spike magnitude    |
| onAimSpikeEnabled        | bool  | TRUE/FALSE   | Spike when aiming            |
| onReloadSpikeEnabled     | bool  | TRUE/FALSE   | Spike on reload              |
| onMouseSpikeEnabled      | bool  | TRUE/FALSE   | Spike on fast mouse movement |
| onEnemySpawnSpikeEnabled | bool  | TRUE/FALSE   | Spike on enemy spawn         |
| attributeScalingEnabled  | bool  | TRUE/FALSE   | Enable attribute scaling     |

The session ID from `SessionID.csv` selects a row in `RoundConfig.csv`. Each value in that row is an index into `LatinMap.csv`, which holds the full settings for one round. Each participant therefore gets a counterbalanced sequence of conditions.

---

## Logging System

All logs are stored in `Data/Logs/` as CSV files. Lead Rush writes 3 logs, which are the round log, the player log and the enemy log.

### 1. Round Log (`RoundData_*.csv`)

| Field                           | Type      | Units/Values  | Description                                     |
|---------------------------------|-----------|---------------|-------------------------------------------------|
| sessionID                       | int       |               | Unique session identifier                       |
| LatinRow                        | int       |               | Which Latin square row is used for this session |
| currentRoundNumber              | int       |               | Current round in session                        |
| sessionStartTime                | string    | timestamp     | When session started                            |
| currentTime                     | string    | timestamp     | Time of log entry                               |
| roundFPS                        | float     | f/s           | Target frame rate for round                     |
| spikeMagnitude                  | float     | ms            | Frame time spike magnitude                      |
| onAimSpikeEnabled               | bool      | TRUE/FALSE    | Spike on aiming enabled                         |
| onEnemySpawnSpikeEnabled        | bool      | TRUE/FALSE    | Spike on enemy spawn enabled                    |
| onMouseSpikeEnabled             | bool      | TRUE/FALSE    | Spike on mouse movement enabled                 |
| onReloadSpikeEnabled            | bool      | TRUE/FALSE    | Spike on reload enabled                         |
| indexArray                      | int       |               | Shuffled config index                           |
| score                           | int       |               | Player score for round                          |
| shotsFired                      | int       |               | Shots fired                                     |
| shotsHit                        | int       |               | Successful hits                                 |
| headshots                       | int       |               | Headshots                                       |
| reloadCount                     | int       |               | Reloads performed                               |
| tacticalReloadCount             | int       |               | Tactical reloads performed                      |
| accuracy                        | float     | 0-1           | shotsHit/shotsFired                             |
| roundKills                      | int       |               | Kills this round                                |
| roundDeaths                     | int       |               | Deaths this round                               |
| distanceTravelledPerRound       | float     | Unity units   | Distance traveled                               |
| delXCumilative                  | float     |               | Cumulative mouse X movement                     |
| delYCumilative                  | float     |               | Cumulative mouse Y movement                     |
| totalMouseMovement              | float     |               | delXCumilative + delYCumilative                 |
| frametimeCumulativeRound        | float     | ms            | Cumulative frame time                           |
| roundFrameCount                 | int       |               | Number of frames                                |
| avgFT                           | float     | ms            | Average frame time                              |
| avgFPS                          | float     | f/s           | Average frame rate                              |
| perRoundAimSpikeCount           | int       |               | Aim spikes triggered                            |
| perRoundReloadSpikeCount        | int       |               | Reload spikes triggered                         |
| perRoundMouseMovementSpikeCount | int       |               | Mouse spikes triggered                          |
| perRoundEnemySpawnSpikeCount    | int       |               | Enemy spawn spikes triggered                    |
| spikeDurationCumulative         | float     | ms            | Total spike duration                            |
| avgSpikeDurationCumulative      | float     | ms            | Average individual spike duration               |
| degreeToShootXCumulative        | float     | degrees       | Cumulative degrees to shoot                     |
| degreeToTargetXCumulative       | float     | degrees       | Cumulative degrees to target                    |
| minAnlgeToEnemyCumulative       | float     | degrees       | Cumulative minimum angle to enemy               |
| enemySizeCumulative             | float     | Unity units   | Cumulative enemy size in view                   |
| degXShootAvg                    | float     | degrees       | Average degrees to shoot                        |
| degXTargetAvg                   | float     | degrees       | Average degrees to target                       |
| enemySizeOnSpawnAvg             | float     | Unity units   | Average enemy size at spawn                     |
| timeToTargetEnemyCumulative     | float     | seconds       | Total time to target enemy                      |
| timeToHitEnemyCumulative        | float     | seconds       | Total time to hit enemy                         |
| timeToKillEnemyCumulative       | float     | seconds       | Total time to kill enemy                        |
| aimDurationPerRound             | float     | seconds       | Total time aiming                               |
| isFiringDurationPerRound        | float     | seconds or ms | Total time firing                               |
| qoeValue                        | int/float | 1-5           | Player-reported QoE                             |
| acceptabilityValue              | bool      | TRUE/FALSE    | Player found round acceptable                   |

### 2. Player Log (`PlayerData_*.csv`)

| Field                    | Type   | Units/Values | Description                     |
|--------------------------|--------|--------------|---------------------------------|
| sessionID                | int    |              | Session ID                      |
| currentRoundNumber       | int    |              | Current round                   |
| roundFPS                 | float  | f/s          | Target frame rate               |
| spikeMagnitude           | float  | ms           | Spike magnitude                 |
| onAimSpikeEnabled        | bool   | TRUE/FALSE   | Spike on aiming enabled         |
| onEnemySpawnSpikeEnabled | bool   | TRUE/FALSE   | Spike on enemy spawn enabled    |
| onMouseSpikeEnabled      | bool   | TRUE/FALSE   | Spike on mouse movement enabled |
| onReloadSpikeEnabled     | bool   | TRUE/FALSE   | Spike on reload enabled         |
| indexArray               | int    |              | Shuffled config index           |
| roundTimer               | float  | seconds      | Time since round started        |
| time                     | string | timestamp    | Time of log entry               |
| mouseX                   | float  |              | Mouse movement X                |
| mouseY                   | float  |              | Mouse movement Y                |
| playerX                  | float  | Unity units  | Player position X               |
| playerY                  | float  | Unity units  | Player position Y               |
| playerZ                  | float  | Unity units  | Player position Z               |
| scorePerSec              | float  | points/sec   | Score accumulated per second    |
| playerRot.w              | float  |              | Player rotation quaternion w    |
| playerRot.x              | float  |              | Player rotation quaternion x    |
| playerRot.y              | float  |              | Player rotation quaternion y    |
| playerRot.z              | float  |              | Player rotation quaternion z    |
| enemyPos.x               | float  | Unity units  | Enemy position X                |
| enemyPos.y               | float  | Unity units  | Enemy position Y                |
| enemyPos.z               | float  | Unity units  | Enemy position Z                |
| frametimeMS              | double | ms           | Frame time (per tick)           |
| isADS                    | bool   | TRUE/FALSE   | Aiming down sights at this tick |

### 3. Enemy Log (`ShotData_*.csv` or similar)

| Field                    | Type   | Units/Values | Description                       |
|--------------------------|--------|--------------|-----------------------------------|
| sessionID                | int    |              | Session ID                        |
| currentRoundNumber       | int    |              | Current round                     |
| sessionStartTime         | string | timestamp    | Session start time                |
| currentTime              | string | timestamp    | Log entry time                    |
| roundFPS                 | float  | f/s          | Target frame rate                 |
| spikeMagnitude           | float  | ms           | Spike magnitude                   |
| onAimSpikeEnabled        | bool   | TRUE/FALSE   | Spike on aiming enabled           |
| onEnemySpawnSpikeEnabled | bool   | TRUE/FALSE   | Spike on enemy spawn enabled      |
| onMouseSpikeEnabled      | bool   | TRUE/FALSE   | Spike on mouse movement enabled   |
| onReloadSpikeEnabled     | bool   | TRUE/FALSE   | Spike on reload enabled           |
| indexArray               | int    |              | Shuffled config index             |
| currentHealth            | float  | (unitless)   | Enemy health at time of log       |
| minAngleToPlayer         | float  | degrees      | Minimum angle to player           |
| angularSizeOnSpawn       | float  | degrees      | Enemy size in field of view at spawn |
| degreeToTargetX          | float  | degrees      | Horizontal angle, enemy to player |
| degreeToTargetY          | float  | degrees      | Vertical angle, enemy to player   |
| degreeToShootX           | float  | degrees      | Horizontal angle at shot          |
| degreeToShootY           | float  | degrees      | Vertical angle at shot            |
| timeToTargetEnemy        | float  | seconds      | Time to first aim at enemy        |
| timeToHitEnemy           | float  | seconds      | Time to first hit enemy           |
| timeToKillEnemy          | float  | seconds      | Time to kill enemy                |
| targetMarked             | bool   | TRUE/FALSE   | Player aimed at enemy             |
| targetShot               | bool   | TRUE/FALSE   | Player shot enemy                 |

### Logging Frequency

| Log        | When an entry is recorded      | When it is written to disk |
|------------|--------------------------------|----------------------------|
| Round log  | Once per round                 | After QoE is submitted     |
| Player log | Every game tick                | At round end               |
| Enemy log  | Each time an enemy is destroyed | At round end              |
