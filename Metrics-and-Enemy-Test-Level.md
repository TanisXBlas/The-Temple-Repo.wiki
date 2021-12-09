In order to find out the best measurements for this level for both the layout of the level and the enemies present here, I went and created a test level to decide what felt right to keep the players immersed in the level. All of these measurements are in Quake Units (QUs) with the exception of the ramp (using degrees for angle of the slope).

# Layout
1. How many Quake units for your narrowest path you want to use?

The narrowest path I would use would be 48 QUs.

2. How wide is the standard path?

The standard path I would use would be ~176 QUs.

3. How wide are standard doorways?

A standard doorway is 48 QU wide.

4. What is the height and width of standard cover?

A standard cover height is 64 QUs and the width would be 16 QU.

5. How tall is a standard jump up?

A standard jump is 32 QU.

6. How far is a standard jump forward (should feel natural and easy)

A standard jump forward is 128 QUs.

7. How far is a difficult jump forward (used sparingly or never)

A difficult jump forward is 224 QUs.

8. How tall is your stair step height? The player should be able to run up it and it should look correct.

One stair step is 8 QUs high.

9. How steep of a walkable ramp do you want to use?
   
A walkable ramp is about 7-15 degrees. Any higher is used SPARINGLY.

10. How tall are ceilings in a basic hallway / room?
   
A basic room would be 192 QUs tall.

11. How tall are ceilings in a confined hallway / small room?
   
A small room would be 128 QUs tall.

12. How long is a short hallway / small room?
   
A short hallway would be 224 QUs long.

13. How long is a long hallway / big room?
   
A long hallway/big room would be 560 QUs long.

# Metrics Tests

### Ramp

Here, I am testing out the slopes of different ramps to fit a natural path up a mountain. I decided having some variety in these heights can make a more dynamic and living world. 
  
![Ramp](https://github.com/TanisXBlas/The-Temple-Repo/blob/main/Images/RampTest.png?raw=true)

### Rooms

Here, I am testing out some measurements for hallways, doorways, and ceiling heights. I made a few "rulers" to help guide me while I'm playing through the level.

![Interior](https://github.com/TanisXBlas/The-Temple-Repo/blob/main/Images/ShackTest.png?raw=true)

# Enemy Tests

Since I had a list of enemies that I wanted to incorporate into this map, I decided to play around with them to get a better understanding of each one to find the best places to have them spawned in.

### Zombie

The Zombie(s) may be a long-ranged monster, but given their low hitpoints to incapacitate, they work best in a group. I tested out one, but it was easy to knock them down. I decided to test out three and found their difficulty increased. You'll need explosives to defeat them completely, but overall they make for a scary encounter if there are several in your way.

![ZombieTest](https://github.com/TanisXBlas/The-Temple-Repo/blob/main/Images/ZombieTest.png?raw=true)

### Scrag

The Scrag is another long-ranged monster that has the ability to fly. It can hover over gaps and large open areas. Given this, they can attack from above. One by itself can be a bit of trouble, so even just a few can make for a deadly encounter. They also have slightly more health than the Zombies and have smooth maneuvers to dodge your shots, so they shouldn't be in as many numbers as the Zombies or else it may be a bit overkill.

![ScragTest](https://github.com/TanisXBlas/The-Temple-Repo/blob/main/Images/ScragTest.png?raw=true)

### Fiend

The Fiend gives us our first sole melee attacker. This monster is very fast and likes to pounce towards you, so large areas make for a good area to fight them. However, to give them an advantage, smaller rooms can keep the player within reach. Standing too close can be a bad call unless you want to get ripped to shreds. They are able to jump over gaps, so it won't do much good trying to use them to help you beat them.

![FiendTest](https://github.com/TanisXBlas/The-Temple-Repo/blob/main/Images/FiendTest.png?raw=true)

### Shambler

The Shambler seems to be very difficult to defeat given your limited resources. Its heavy hitting lightning and smash moves make it especially dangerous from up close or a distance. It doesn't have unlimited range, and won't attack if there is a large gap between you and itself. I figured a relatively large area with some cover allows for a fair fight. Gaps in the floor can serve too much advantage to the player because the Shambler doesn't always recognize a path to the player.

![ShamblerTest](https://github.com/TanisXBlas/The-Temple-Repo/blob/main/Images/ShamblerTest.png?raw=true)