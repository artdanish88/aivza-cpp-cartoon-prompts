# The 10 prompts

Paste them one by one, in order, into an AI that can run code on your PC and look at its own pictures (for example Claude Code). Use a new, empty folder.

After every prompt ask for a sheet (many small pictures on one page), look at it, say what is ugly, and do not go on before it is better.

## Prompt 1 of 10: The paint machine (renderer)

```
Check first if this PC has a C++ compiler and ffmpeg. If not, tell me in simple steps how to install them, and wait for me. Then write a C++17 program with no libraries, in a file whatif.h, that renders a 3D cartoon with signed distance shapes: ball, tube, box, can, ring, curve, with smooth blending. Put a bounding ball around every group so rays skip it. Warm sun with soft shadow, cool sky light, ambient occlusion, edge light, gamma-correct colour. Use at most 9 threads at low priority. Send the pictures to ffmpeg. Add a sheet mode that puts many small pictures into one jpg.
```

## Prompt 2 of 10: The boy

```
Add an original cartoon boy, about 1.9 units tall: big head, big eyes with eyelids, thick eyebrows, one big hair wave, orange hoodie, blue shorts, teal shoes. Give him a skeleton with two-bone IK for arms and legs, and a Pose struct with every angle. Hair and hood follow late on springs.
```

## Prompt 3 of 10: The face

```
Add a face: 13 mouth shapes cut into the head with teeth and tongue, and a function that takes a timed list of shapes. Add blinks, gaze, eyebrow height and worry. Simple cartoon mouths, no coloured lips. Show me a sheet with the whole face for every shape, and fix what looks wrong.
```

## Prompt 4 of 10: The walk

```
Add a walk cycle where the walked distance drives the legs, so a foot on the floor never slides. Heel first, roll over the toes, hips and shoulders turn against each other, head bobs. Long steps: the front leg is almost straight when the heel lands, he must not crouch or shuffle. Write a small test that measures foot sliding.
```

## Prompt 5 of 10: The places

```
Build two rich sets: a morning bedroom with strong sunlight through a window that makes a bright patch and clear shadows on the back wall, and a street with houses, trees and clouds. Build a yellow school bus.
```

## Prompt 6 of 10: The story film

```
Write a separate film file for the story: What if your shadow was stronger than you? Five shots of about 2.4 seconds. In the bedroom: he yawns with his shadow on the wall; he walks past the wall and his shadow stops; close-up where he says 'Wait... my shadow stopped?!'; the shadow comes off the wall as a dark giant with glowing eyes, three times his size. On the street: it picks the bus up from the road and lifts it over him, and his fear turns into a grin. Every move needs a small move the other way first, then too far, then settle. The camera never stands still.
```

## Prompt 7 of 10: The strict teacher

```
Make a sheet of 24 pictures for every shot. Look at it like a strict animation teacher, list what is stiff, hidden or ugly, fix it, and look again. Check these four: is the giant really much bigger than the boy in the picture, is anything cut off at the edge, does fear look like fear with the sound off, does the boy crouch when he walks?
```

## Prompt 8 of 10: The real render

```
Render the final film in 1080p in the background, one file per shot, and keep finished shots, so that I can stop and go on later. Then join them and tell me the seconds per picture.
```

## Prompt 9 of 10: The honest look

```
Look at the finished film again as twelve pictures in a row for each shot. Tell me honestly what is still weak and what it would cost to fix.
```

## Prompt 10 of 10: Your next story

```
Keep the renderer, the boy, the walk and the sets. Write only a new film file for: What if your sneeze could move a bus?
```

Notes

- After the second test, the beginning of prompt 1 (the PC check and the file name) and the wording of prompt 10 were changed. These two changes are untested.
- Prompt 8 asks for 1080p. In our second test it was run at 960x540 to save time.
- In prompt 10, put your own idea in place of the sneeze.
