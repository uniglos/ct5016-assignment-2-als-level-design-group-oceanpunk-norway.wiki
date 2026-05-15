Some players were still getting confused about what they needed to do in the target puzzle, so I added lights above the door which glow when a target has been shot, to reward the player and make them realise they are progressing in the puzzle.

<img width="715" height="613" alt="image" src="https://github.com/user-attachments/assets/439b1167-b0ac-4a60-b86a-a15e47959761" />

Another change that I made to the target puzzle room was a simple mini-boss who is larger, has more health than and deals more damage than the other enemies in response to complaints that this part of the level was too easy.

<img width="666" height="794" alt="image" src="https://github.com/user-attachments/assets/08a369c3-6c93-47f3-9dba-62804f725d8a" />

Running out of ammo was another complaint made by players, so I decided to make some more ammo pickups and tripled their model size to make them more visible so that the players don't walk past them without realising.

<img width="1013" height="590" alt="image" src="https://github.com/user-attachments/assets/a12fbbb5-3736-4e89-a0f2-bab426b794eb" />

One large issue pointed out by a player was that the ice block in one of the secret rooms could be pushed completely against the wall, causing a soft lock. I fixed this by simply adding a small wall in front of it so that the player can still push it from any direction, the same solution I used for the final part of the level.

<img width="1009" height="678" alt="image" src="https://github.com/user-attachments/assets/8edc3468-465f-49ea-b486-a4a26f5f0852" />

To solve the issue of players finding enemy encounters too easy, I increased the base damage of all basic enemies from 15 to 20. Now the player will need to be more careful in enemy encounters to avoid being killed.
 
The number of enemies in the level was quite a controversial topic in the second playtest, with most players saying there is just enough but still a significant percentage thinking there are too many. To combat this, rather than removing any enemies, I added a new room to the side of the first corridor which contains no enemies, but rather a platforming challenge where the player must jump across and avoid moving platforms which I created using a blueprint. If the player falls into the water (implemented using Unreal's water plugin) they will die from colliding with a kill zone volume. The end of this room leads to the target puzzle room, allowing the player to bypass the room with the most enemies, but still having to deal with them after this room so that they still have the full gameplay experience. The player also gets much more freedom with this addition as they now have 3 separate routes to the target puzzle room: the high and low ground of the corridor as well as the new platforming challenge room.

<img width="1219" height="807" alt="image" src="https://github.com/user-attachments/assets/b53e620f-aec3-4f6c-be07-4dc7032e5aa9" />

<img width="768" height="624" alt="image" src="https://github.com/user-attachments/assets/5aca2efa-7be9-471e-a92e-8fa8f7d1597d" />

<img width="600" height="242" alt="image" src="https://github.com/user-attachments/assets/5796d470-9e9d-4135-bfde-621751add71b" />

Then, I added materials and made some smaller changes to the geometry as well as some barrel models to add more detail to the level and reinforce its' viking and naval theme such as windows with a cross pattern of wood showing the ice outside, wooden fences acting as railings on the high ground and metal rings around the wood pillars to give it the style of a ship's mast. I also positioned the barrels in the first room of the level in such a way that they can be used to climb on, offering the player with another way of getting to the high ground.

<img width="878" height="768" alt="image" src="https://github.com/user-attachments/assets/2a4c9e0c-1fcc-4bde-937e-bd75ca7a55b2" />

Finally, I closed the level off by having the player meet with their brother, frozen in ice at the end of the level, indicating to the player that the mission is complete.

<img width="739" height="626" alt="image" src="https://github.com/user-attachments/assets/74bdd352-2e44-4af0-a813-d3b48df5d8dc" />
