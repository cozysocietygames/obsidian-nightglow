# Index
%% Landmark
%%
# Objectives
%% What the team is trying to achieve by building this system. %%
Design a system of gatherable and usable items that:
- act at the core of the Economy system by:
	- defining different kinds of utility, availability, and geographical distribution, indirectly affecting supply and demand.
- act at the core of the Crafting system by:
	- defining fun crafting loops.
- represent the fiction of rebuilding Pokemon society by:
	- being Pokemon-related
# Overview
%% A summary of how the system should behave once built. %%
An item is simply defined by the composition of its Properties. A Property is typically referred to by its label for simplicity but can be a complex object with fields attached. For example, a Blue Apricorn can be composed of the following properties: `Apricorn`, `Dry`,  and `Blue`. A Cheri Berry might be composed of `Berry`, `Spicy (value:10)`,  `Smooth (value:25)`, `Cures Paralysis`,  and `Red`.

It is important that if we do give items a "primary category" for inventory management, properties should not be dependent on them. (ie. A property like `Hard` may be attached to a `Material (Cat.)` item like Wood to indicate structural properties, but it may also be attached to a `Food (Cat.)` item like Chesto Berry to indicate a food texture. But vice versa is not necessarily true: the category may be dependent on the properties. i.e., we may decide Stone is primarily under the Material category because it has many material-ish properties.)
# Behavior, Interface, Mechanics
%%  How the system works, in technical language, as specific as possible. %%
## Item Categories


# Balance
%% Progression calculations, level scaling, probabilities. For smaller systems, a table is enough. %%
# Analytics
%% Data to track. %%
# References
%% References needed to understand the system. %%



%% Optional Sections
# Art
# Audio

