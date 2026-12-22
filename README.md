# Ice Mage

**Try it: https://staafl.github.io/icemage/**

Ice Mage is a figure skating planner. You build a practice sequence one element at a time, and it draws the blade tracing on an overhead rink so you can see where the sequence takes you.

## What it does

- **Turns and steps:** three turns, brackets, rockers, counters, loops, twizzles, mohawks, choctaws, crossovers, chassés, cross rolls, changes of edge and straight lines.
- **Jumps:** Axel, Lutz, Flip, Loop, Salchow, Toe loop, Waltz jump and Euler, with 1–4 rotations. A jump can only be added from its take-off edge. Each jump can rotate anticlockwise or clockwise.
- **Spins:** upright, sit, camel and layback, or a combination with changes of position and foot. Each spin can rotate either way, separately from your jumps.
- **On the ice:** tracings are coloured by foot (left blue, right pink). Each edge's arrow shows the way you travel: hollow on an outside edge, filled on an inside edge. Foot, arrow and the way the curve turns tell you the edge, so edge labels (LFO, RBI…) and dashed inside edges are off by default; switch them on with **Edge labels** and **Dashes**. Jumps show a dotted flight path and a dot where the toe pick goes in. Hockey markings and the judges' stand help with orientation.
- **Shaping:** set each edge's radius, length and speed. Ice Mage shows how far and how long each edge is, and how much lean it needs.
- **Playback:** play the sequence back with a skater marker that shows which way you face, with total and elapsed time and distance.
- **Music:** drop an audio file on the rink and set where in the track the sequence starts. The music plays, pauses, seeks and changes speed with the preview.
- **Sharing:** **Share** copies a link that opens your sequence for anyone. **Clear** removes everything after the start edge.
- **Notes:** add a note to any element, plus a title and notes for the whole programme. Notes are saved, shared and copied with the sequence.
- **Printing:** **Print** gives a one-sheet layout (A4 portrait) with the whole rink, edges numbered #1, #2… and a table of every element with its timing, music time and notes. Choose *Save as PDF* in the print dialog for a file.
- **Video:** **Export video** records the playback, with the music if a track is loaded, and saves it as an MP4 (or WebM where the browser can't make MP4). Recording runs in real time, so keep the tab open and visible until it finishes.
- **Examples:** the **Examples** menu loads ready-made routines: a three-turn drill, a crossover circle with a mohawk, first jumps, a step sequence and a short programme outline. Undo brings your own sequence back.

## Using it

1. Choose your starting foot, direction and edge under **Start**, and drag the ice to move the start point.
2. Pick the next element from **Next element**. The new edge appears on the rink.
3. Click any edge to select it and adjust it in **Selected**.
4. Press **Play** to watch the sequence. Drag the scrubber to move through it. The rink and player stay in view while you scroll, and on wide screens the side panel scrolls on its own.

Your current sequence and any sequences you save are kept in your browser only. Music files are played locally and never uploaded, so after a reload you add the file again (its start point is remembered). A shared link carries the sequence itself, plus the music's name and start point but not the file.

## Running it locally

Ice Mage is a single file. Open `index.html` in a browser, or serve the folder with any static web server.
