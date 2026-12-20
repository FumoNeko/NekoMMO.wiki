# Description
Excavation is a skill in NekoMMO that is based on gathering blocks typically broken with a shovel. At high levels of excavation, the player can uncover additional treasures within blocks broken with a shovel.

# Leveling Up
Excavation levels up through digging specific blocks with a shovel. The max level is 1000. The amount of experience gained is configurable in config/experiencebases.yml.

## Default Experience Values
| Block              | Experience Gained |
| ------------------ | ----------------- |
| clay               | 40                |
| dirt               | 40                |
| grass              | 40                |
| retro grass        | 40                |
| gravel             | 40                |
| sand               | 40                |
| soul sand          | 40                |
| mud                | 80                |
| scorched dirt      | 40                |
| scorched grass     | 40                |
| rich scorched dirt | 60                |
| brimsand           | 40                |
| sulfur block       | 40                |

## Level Curve
Experience is hardcoded to be a linear curve. The formula for the experience cap for each level is:

$1000 + (20 \times \text{CurrentLevel})$

You can calculate the total experience required to reach a level from level 0 using the formula:
$(1000 \times \text{Level}) + (10 \times \text{Level}) \times (\text{Level} − 1)$

For example level 10:

$(1000 \times 10) + (10 \times 10) \times (10-1)$

$10,000 + 100 \times 9$

$10,000 + 900$

$10,900$

| Level | XP To Next Level | Total XP from 0 |
| ----- | ---------------- | --------------- |
| 0     | 1,000            | 0               |
| 1     | 1,020            | 1,000           |
| 2     | 1,040            | 2,020           |
| 3     | 1,060            | 3,060           |
| 10    | 1,060            | 10,900          |
| 50    | 1,200            | 74,500          |
| 100   | 3,000            | 199,000         |
| 200   | 5,000            | 598,000         |
| 300   | 7,000            | 1,197,000       |
| 500   | 11,000           | 2,995,000       |
| 999   | 20,980           | 10,969,020      |
|1000   | MAX              | 10,990,000      |

# Treasures
## Behavior
Treasure drops roll on breaking any block in its table. You cannot roll multiple treasures at once. The chance to drop any treasure does not scale with level, it is fixed to the drop chance in table. The minimum level describes the level at which the treasure can be rolled (you cannot get glowstone dust from dirt before excavation level 50, for example)

## Default Treasures
The defaults are configured as follows:
| Treasure       | Block Broken | Minimum Level | Chance | 
| -------------- | ------------ | ------------- | ------ |
| stick          | mud          | 10            | 2%     |
| glowstone dust | dirt, grass, retro grass, sand | 50 | 5% | 
| feather        | mud          | 50            | 1%     |
| gunpowder      | gravel       | 100           | 10%    |
| slime ball     | clay         | 150           | 5%     |
| bone           | gravel, mud  | 200           | 10%    |
| apple          | grass, retro grass | 250           | 0.1%   |
| egg            | grass, retro grass | 250           | 1%     |
| string         | clay         | 250           | 5%     |
| diamond        | dirt, grass, retro grass, sand, gravel, clay, soul sand, mud | 350           | 0.13%  |
| red mushroom   | dirt, grass, retro grass, mud | 500           | 0.5%   |
| brown mushroom | dirt, grass, retro grass, mud | 500           | 0.5%   |
| bucket         | clay         | 500           | 0.1%   |
| clock          | clay         | 500           | 0.1%   |
| soul sand      | sand         | 650           | 0.5%   |
| cake           | dirt, grass, retro grass, sand, gravel, clay, soul sand | 750           | 0.05%  |
| cobweb         | clay         | 750           | 5%     |
| quartz         | dirt, grass, retro grass, sand, gravel, soul sand | 850           | 0.5%   |
| netherrack     | gravel       | 850           | 0.5%   |
| sulfur         | brimsand, sulfur block, scorched dirt, scorched grass, rich scorched dirt | 25 | 4% |
| coal           | dirt, gravel, scorched dirt | 75 | 3% |
| nethercoal     | scorched dirt, scorched grass, rich scorched dirt, brimsand | 300 | 2% |
| raw iron ore   | gravel, dirt | 400 | 0.3% |
| raw gold ore   | gravel, sand, rich scorched dirt | 600 | 0.1% |
