# Biggest Imapcts of release 2!

## I worked on the crit and refinement system.

***
### How do they work ?
Let me start with the crit system since it works in a very simple way. When a projectile is instantiated, it is assigned to be a critical hit or a normal hit. This system was inspired by TF2 and how they handle their crits. Critical hits are currently displayed in yellow while normal hits are displayed in red.

The refinement system works by checking if the weapon you are picking up is already eqquiped. If so, it will increase the weapons stats by refining it. It can currently increase the weapons damage, crit chance and crit damage.

***
![Release2GIF](https://user-images.githubusercontent.com/71297100/162360442-446c5065-3d60-4f11-b5b6-ded7038a5a2d.gif)


***

## A more technical explaniton of the refine system :

Every weapon is shares a "Weapon" script. This script is an abstract script that has all the information every single weapon will have. In the base "weapon" script, there are three bools called "RefineCritChance", "RefineCritDamage" and "refineDamage".

These bools are used to identify which stats should be upgraded depending on the weapon you are upgrading. These values are then passed into the refine script when a refinement is called and checked to see which stats the refine script should upgrade. 
![image](https://user-images.githubusercontent.com/71297100/162362704-7e992e71-08e4-42ba-b3d1-5586bbd5c565.png)

Since every weapon gameobject has a Weapon script and a refine script, I can simply change the scrpit attached to the same game object as the refine script. In this case, I change the values according to the bools who were passed into the refine script to increase the weapons power.

![image](https://user-images.githubusercontent.com/71297100/162362781-dff72d41-6cf6-41a2-a0ac-eb12caba8924.png)


***

After finishing these two sytems. Most of my time was spent fixing bugs and cleaning up the game so we could get the play testing demo build ready.