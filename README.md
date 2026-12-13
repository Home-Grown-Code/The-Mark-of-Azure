## GAME NAME HERE
bla bla bla

## Journal

### Day 1-2
I am locked in and realized this game might be good for once, so im starting a journal so I can record myself making it. 
For the first few days, I was making the character movement system. I settled on a state-based hero controller that only uses if statements to optimize code performance and avoid while loops.
I finished the basic side-to-side movement using basic Unity movement systems and the basic jump without the holding mechanic, but there are a few small errors with the jump and clipping. I am hoping to make/get my own art soon, but for now im using this https://clembod.itch.io/warrior-free-animation-set from itch.io. We will see if I end up making my own.
Also, Copilot is very helpful in identifying why random errors happen, like why all my Vector2s return fatal errors.

### Day 3
This whole day I worked on the mantle system. I started by deciding I wanted to make it so when a corner is hit, it starts climbing. My system used a physics raycast to detect a sphere that I put on each corner and then slowly, over a few seconds, moved up at a set velocity. This works by, in my state machine, turning on is mantling, and while that is true, all the other states are false so they can't move.

### Day 4-5
I was in the car on the way to WI for Thanksgiving; I rewrote the Mantle system because the old way would not work well once animated. How it works now is when a raycat at the top of the player doesn't hit a wall, and the one near the middle does, it sets the point to a the MathF.Floor(); and then moves up, and this will let me make an animation that uniformly whenever you mantle. *This also elevated a bug that I was having with the detection of the circle at the corners.*  After that, I started working on my own pixel art for
a tile system im not sure if I will use one yet, but it's good for testing at least.
<img width="192" height="64" alt="grassTilesOne" src="https://github.com/user-attachments/assets/da08fc5d-0503-45ec-afaa-4d8f12b04dca" />
