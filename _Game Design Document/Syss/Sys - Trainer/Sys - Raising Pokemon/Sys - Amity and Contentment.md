#discuss 
# Index
%% Landmark
%%
# Objectives
%% What the team is trying to achieve by building this system. %%
Design a system that:
* Feels more of a game than a chore
* Simulates some scaling difficulty of raising more and more Pokemon at a time
	 ![[Pasted image 20261031104352.png|287]]
* Creates some consequences such as Pokemon running away if they are not cared for well enough.
* 
# Overview
%% A summary of how the system should behave once built. %%
The old system used a single stat (Amity) to determine a Pokemon's likelihood of running away: for every number it went below 20, it became more likely for it to run away.

This new system intends to give players sufficient breathing room: the necessary parts (obligations) of raising a Pokemon should be low-frequency repeated tasks, while the only high-frequency tasks should be optional, but extra rewarding. Essentially, the design should revolve around Positive Reinforcement.

# Behavior, Interface, Mechanics
%%  How the system works, in technical language, as specific as possible. %%

Consider the minimum necessary obligation of raising a Pokemon to be:
- Feed each of them `minprtn = 2` portions per week.
Consider the following optional actions that might supplement the care of a Pokemon:
- Feed each of them with a complex diet.
- Feed each of them more than their minimum portions.
- Grooming them.

## Friendship
Friendship goes from 0 to 255, and is the standard stat in Pokemon.
## Amity
Amity 
## Contentment
### Proposal 1
Contentment is tracked purely by the temporary buffs or debuffs that a Pokemon has. Proposed buffs and debuffs:
#### Portions
Based on the number `p` of portions they had last week:
- `+10 Abundant Portions last week`: `p > minprtn`
- `+0  Sufficient portions last week`:  `p = minprtn`
- `-10 Too few portions last week`: `0 < p < minprtn` 
- `-20 No portions last week`: `p = 0` 

#### Diet Complexity
Based on the variety of food they ate last week:
- `+10 Complex Diet` - ate at least one full meal
- `+0` - 

# Balance
%% Progression calculations, level scaling, probabilities. For smaller systems, a table is enough. %%
# Analytics
%% Data to track. %%
# References
%% References needed to understand the system. %%



%% Optional Sections
# Art
# Audio

