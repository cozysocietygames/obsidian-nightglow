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
# Overview
%% A summary of how the system should behave once built. %%

* The old system assigned Amity which decreased every time a Pokemon fainted, and increased every time they leveled up. If it ever went below 20, every time you visited the map it would perform an RNG check to make the Pokemon run away.
* This created an aversion to letting your Pokemon faint, which isn't necessarily against our goals? But it's effectively very unforgiving, because fainting *is* a common possibility, and loss *should* be a natural part of growth. Meanwhile, leveling up only gets harder the higher their current level, which means significantly less chances for them to increase their Amity.
		* This in turn gave greater value to Amity-increasing items like: Amity Candies, Amity Cake Slices, and Amity Whole Cakes.

This new system intends to give players sufficient breathing room: the necessary parts (obligations) of raising a Pokemon should be low-frequency repeated tasks, while the only high-frequency tasks should be optional, but extra rewarding. Essentially, the design should revolve around Positive Reinforcement.

# Behavior, Interface, Mechanics
%%  How the system works, in technical language, as specific as possible. %%

Consider the minimum necessary obligation of raising a Pokemon to be:
- Feed each of them `minprtn = 2` portions per week.
Consider the following optional actions that might supplement the care of a Pokemon:
- Feed each of them with a complex diet.
- Feed each of them more than their minimum portions.
- Grooming them.

## Fondness
Fondness is a measure of how much the Pokemon likes their Trainer. Thus, the moves Return and Frustration will depend on this value. 

Thus, we can retain the maximum at 255. 
## Trust
Trust is what determines whether or not a Pokemon will run away. `0 Trust` and `Max. Fondness` would mean they are very fond of the trainer but do not trust them with their life at all. `Max. Trust` and `0 Fondness` would mean they are not necessarily fond of their trainer but they trust that they can take care of them so they have no real desire to leave.
### Proposed Model 1
Trust decreases when a Pokemon faints while 

A Pokemon's desire to escape is directly related to their Trust.

| Trust                | Desire To Escape         |
| -------------------- | ------------------------ |
| `Trust = 0`          | `DesireToEscape = 100`   |
| `1 <= Trust <= 9`    | `DesireToEscape = 10`    |
| `10 <= Trust <= 19`  | `DesireToEscape = 2`     |
| `20 <= Trust <= 100` | `DesireToEscape = 0`<br> |

An attempt to escape will be made upon certain conditions being triggered. (Start of each day? First time you explore each day?) The chance that they do escape is equal to `DesireToEscape %` . 
## Contentment
### Proposed Model 1 - Weekly Model
Contentment is evaluated weekly. At the start of each week, all Contentment modifiers expire and they gain new modifiers based on activity last week. The Pokemon's Contentment for the current week is derived from the sum total of those modifiers.
#### Portions
Based on the number `p` of portions they had last week:
- `++ Satisfying Portions`: `p = minprtn + 1`
- `+  Enough Portions`:  `p = minprtn`
- `-  Few Portions`: `0 < p < minprtn` 
- `-- No Portions`: `p = 0` 

If we want to control pacing, we could track what days the portions were fed, and make sure they are at least on different ways. If they ate a disproportionate number of portions in one day, we could introduce a negative modifier:
- `- Irregular Eating`: More than two portions within one day
	- This makes the optimal strategy to feed a Pokemon on at least two days: if they want to trigger `Satisfying Portions`, they'll need 3 portions, which have to be fed on at least two separate days. 

#### Diet Complexity
Based on the variety of food they ate last week:
- `+ Had a Meal` : ate at least one meal last week
- `+ Had a Snack` : ate at least one snack last week
- `- Survivalist Diet` : did not eat a snack or a full meal last week

Based on the flavor of food they ate last week:
- `+ Good Taste`: ate more portions with flavors that they liked than they disliked
-  `- Bad Taste`: ate more portions with flavors that they disliked than they liked.
#### Groomed
Based on whether or not they were groomed last week:
- `+ Groomed`: they were groomed at least once last week

#### Streak
Based on their Contentment last week:
- `+ Feeling Loved` if net [[Sys - Fondness, Trust, and Contentment#Contentment|Contentment]] was positive last week
- `- Feeling Unloved` if net [[Sys - Fondness, Trust, and Contentment#Contentment|Contentment]] was negative last week

#### Experiences
* `- Devastating Loss` if Pokemon lost against an opponent significantly stronger than them last week.
* `- Distressing Loss` if Pokemon lost against an opponent that isn't significantly stronger than them last week.
### Proposed Model 2 - Daily Model
Contentment is evaluated daily. At the start of each day, _some_ Contentment modifiers expire depending on their expiry dates and _some_ new modifiers are gained. The Pokemon's Contentment for the current day is derived from those buffs.
#### Portions
- `Recently Fed (7d)`: gained upon eating a portion. When more than one is gained it is presented as a single modifier with several stacks: each one's expiry is tracked differently. 

If we want to control pacing, we could add a negative modifier called:
- `- Overeating (1d)` : gained upon eating a portion while the largest remaining duration of `Recently Fed` is greater than a certain threshold, depending on how much we want to restrict it.

- `++ Satisfying Portions (1d)`: evaluated at the start of the day, and gained if they have more stacks of `Recently Fed` than `minprtn` (and if `Overeating` isn't present). Immediately reevaluated upon eating a portion.
- `+ Enough Portions (1d)`: evaluated at the start of the day, and gained if they have stacks of `Recently Fed` equal to `minprtn` (and if `Overeating` isn't present). Immediately reevaluated upon eating a portion.
- `- Few Portions (1d)`: evaluated at the start of the day, and gained if they have less stacks of `Recently Fed` than `minprtn` Immediately reevaluated upon eating a portion.
- `-- No Portions (1d)`: evaluated at the start of the day, and gained if they have no stacks of `Recently Fed`.  Immediately reevaluated upon eating a portion.
#### Diet Complexity
Based on the variety of food they ate last week:
- `+ Had a Meal (7d)`: gained  upon eating a meal. Duration refreshes if this is acquired again while this is active.
- `+ Had a Snack (7d)` : gained upon eating a snack. Duration refreshes if this is acquired again while this is active.
- `- Survivalist Diet (1d)` : gained at the start of the day if neither `Full Meal` or `Snack` are present.

Based on the flavor of food they ate today:
- `+ Good Taste (1d)`: gained upon eating a portion whose flavor they liked. (NOT mutually exclusive with `Bad Taste`)
-  `- Bad Taste (1d)`: gained upon eating a portion whose flavor they disliked.
#### Groomed
Based on whether or not they were groomed last week:
- `+ Groomed (7d)`: gained upon grooming.
#### Streak
Based on their Contentment right before daily reset:
- `+ Feeling Loved (1d)` if net [[Sys - Fondness, Trust, and Contentment#Contentment|Contentment]] was positive before daily reset
- `- Feeling Unloved (1d)` if net [[Sys - Fondness, Trust, and Contentment#Contentment|Contentment]] was negative before daily reset
#### Experiences
* `- Devastating Loss (3d)` if Pokemon loses against an opponent significantly stronger than them.
* `- Distressing Loss (1d)` if Pokemon loses against an opponent that isn't significantly stronger than them.
# Balance
%% Progression calculations, level scaling, probabilities. For smaller systems, a table is enough. %%
# Analytics
%% Data to track. %%
# References
%% References needed to understand the system. %%



%% Optional Sections
# Art
# Audio

