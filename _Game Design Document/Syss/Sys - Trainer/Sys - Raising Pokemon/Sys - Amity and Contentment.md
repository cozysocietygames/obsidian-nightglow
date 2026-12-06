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
### Proposal 1 - Weekly Model
Contentment is evaluated weekly. At the start of each week, all Contentment modifiers expire and they gain new modifiers based on activity last week. The Pokemon's Contentment for the current week is derived from the sum total of those modifiers.
#### Portions
Based on the number `p` of portions they had last week:
- `++ Abundant Portions`: `p > minprtn`
- `+  Sufficient Portions`:  `p = minprtn`
- `-  Few portions`: `0 < p < minprtn` 
- `-- No portions`: `p = 0` 

#### Diet Complexity
Based on the variety of food they ate last week:
- `+ Complex Diet` : ate at least one full meal last week
- `+  Simple Diet` : ate at least one snack but no full meal last week
- `- Survivalist Diet` : did not eat a snack or a full meal last week

Based on the flavor of food they ate last week:
- `+ Enjoyable Flavors`: ate more portions with flavors that they liked than they disliked
-  `- Unenjoyable Flavors`: ate more portions with flavors that they disliked than they liked.
#### Groomed
Based on whether or not they were groomed last week:
- `+ Groomed`: they were groomed at least once last week

#### Streak
Based on their Contentment last week:
- `+ Cared For` if net [[Sys - Amity and Contentment#Contentment|Contentment]] was positive last week
- `- Uncared For` if net [[Sys - Amity and Contentment#Contentment|Contentment]] was negative last week


### Proposal 2 - Daily Model
Contentment is evaluated daily. At the start of each day, _some_ Contentment modifiers expire depending on their expiry dates and _some_ new modifiers are gained. The Pokemon's Contentment for the current day is derived from those buffs.
#### Portions
Based on :
- `+ Recently Fed (4d)`: gained upon eating `minprtn/2` in a day. Duration does not renew when fed again. Upon expiry, this modifier transforms into `Satiated`.
	- While this is active, they may gain a submodifier of whether they have eaten more portions 
- `+ Satiated (3d)`: gained upon expiry of `Recently Fed`. 

#### Diet Complexity
Based on the variety of food they ate last week:
- `+ Complex Diet` : ate at least one full meal last week
- `+  Simple Diet` : ate at least one snack but no full meal last week
- `- Survivalist Diet` : did not eat a snack or a full meal last week

Based on the flavor of food they ate last week:
- `+ Enjoyable Flavors`: ate more portions with flavors that they liked than they disliked
-  `- Unenjoyable Flavors`: ate more portions with flavors that they disliked than they liked.
#### Groomed
Based on whether or not they were groomed last week:
- `+ Groomed`: they were groomed at least once last week

#### Streak
Based on their Contentment last week:
- `+ Cared For` if net [[Sys - Amity and Contentment#Contentment|Contentment]] was positive last week
- `- Uncared For` if net [[Sys - Amity and Contentment#Contentment|Contentment]] was negative last week


# Balance
%% Progression calculations, level scaling, probabilities. For smaller systems, a table is enough. %%
# Analytics
%% Data to track. %%
# References
%% References needed to understand the system. %%



%% Optional Sections
# Art
# Audio

