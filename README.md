# Ice Mage

**Try it: https://staafl.github.io/icemage/**

Ice Mage is a figure skating planner. You build a practice sequence one element at a time, and it draws the blade tracing on an overhead rink so you can see where the sequence takes you.

## What it does

- **Turns and steps:** three turns, brackets, rockers, counters, loops, twizzles, mohawks, choctaws, crossovers, chassés, cross rolls, changes of edge, straight lines and curves. A **Curve** can be on either foot and bend left or right; a straight line can choose which way it ends bending. Every button shows the element's short code, e.g. **Three turn (3)**.
- **Jumps:** Axel, Lutz, Flip, Loop, Salchow, Toe loop, Waltz jump and Euler, with 1–4 rotations. A jump can only be added from its take-off edge. Each jump can rotate anticlockwise or clockwise.
- **Spins:** upright, sit, camel and layback, or a combination with changes of position and foot, with or without a flying entry. Each spin can rotate either way, separately from your jumps.
- **Misc:** a toe stop & push back that reverses direction (drawn as a very tight three turn), and butterfly, split jump, stag jump and bunny hop (from any edge, landing on the edge you pick). Switch on **More moves** under **Settings › Show** for many more: positions held on the current edge (spread eagle, Ina Bauer, spiral, hydroblade, cantilever, lunge, shoot the duck, drag, Biellmann spiral, layback Ina Bauer, Charlotte, teapot, swing roll, knee slide), moves on the spot timed like In place (pivot and two-foot spin with a number of turns, toe steps), and more small jumps (half flip, half lutz, half loop, falling leaf, mazurka, Russian split, ballet jump, tuck jump, backflip, raspberry twist, cartwheel). None of these are on the Scale of Values, so they get no score rows.
- **Poses and in-place choreography:** every programme has an **Opening pose** and a **Closing pose** (2 s each by default) at the two ends of the element list; select one to change its duration or add a note. The skater stands still for both, and they don't count as programme time, which, as in competition, runs from the first movement to the last. **In place (IP)**, in the Misc group, is choreography on the spot: it has only a duration, counts as programme time and leaves the skater on the same edge. To put it at the very start, click the arrow after the Opening pose.
- **On the ice:** tracings are coloured by foot (left blue, right pink). Each edge's arrow shows the way you travel: hollow on an outside edge, filled on an inside edge, with a double base when you're skating backward. Foot, arrow and the way the curve turns tell you the edge, so edge labels (LFO, RBI…) and dashed inside edges are off by default; switch them on with **Edge labels** and **Dashes** under **Settings**. Jumps show a dotted flight path and a dot where the toe pick goes in. Hockey markings and the judges' stand help with orientation.
- **Shaping:** set each edge's radius, length and speed. Ice Mage shows how far and how long each edge is, and how much lean it needs.
- **Playback:** play the sequence back with a skater marker that shows which way you face, with programme time and distance. The poses play too, and the clock shows which one you're in.
- **Music:** drop an audio file on the rink, or choose one under **Settings**, and set where in the track the sequence starts. The opening pose begins at that point. The music plays, pauses, seeks and changes speed with the preview.
- **Sharing:** **Share** copies a link that opens your sequence for anyone, and shows it with **Copy link** and **Copy as text**; click **Share** again to close it. **Clear** removes everything after the start edge.
- **Notes:** add a note to any element, plus a title and notes for the whole programme under **Settings**. Notes are saved, shared and copied with the sequence.
- **Printing:** **Print** gives a one-sheet layout (A4 portrait) with the whole rink, edges numbered #1, #2… and a table of every element with its programme time, music time and notes. Choose *Save as PDF* in the print dialog for a file.
- **Video:** **Export video** records the playback, with the music if a track is loaded, and saves it as an MP4 (or WebM where the browser can't make MP4). Recording runs in real time, so keep the tab open and visible until it finishes.
- **Scoring:** **Scoring** opens a score sheet built from the programme: every jump (up to three in a row make a combination), every spin with a level picker, plus step and choreographic sequences you add yourself. Base values come from the ISU Scale of Values and every mark starts at the best possible (GOE +5, level 4, 10.00 for Composition, Presentation and Skating skills), with a factor for women's or men's short or free programme. Change any base value, GOE, level or component to see what a realistic score would be. Deductions, the second-half bonus and the rules on repeated jumps aren't included. The sheet is saved and shared with the programme. Print it on its own from the sheet, or after the element list from **Print**, either pre-filled or blank (element codes only) for marking by hand.
- **Examples:** the **Examples** menu loads ready-made routines: a three-turn drill, a crossover circle with a mohawk, first jumps, a step sequence, a short programme outline, and "Fix the Lutz", which has a broken jump to practise fixing. Undo brings your own sequence back.

## Using it

1. Under **Settings**, give the programme a title (a new one starts with the date and time). Select the **Opening pose** in the element list to choose the starting foot, direction, edge and heading, and drag the ice to move the start point.
2. Pick the next element from **Next element**. The new edge appears on the rink. To add elements somewhere else, click the **›** arrow between two items in the element list: the panel becomes **Insert element**, and new elements go in there and keep going in after each other until you click the arrow again, press Esc or choose **Add at end**. Everything after an insert follows on from the new edge. If an element no longer fits, such as a jump whose take-off edge has changed, the arrow before it turns red with the reason under it. The **×** on an element removes it; Undo brings it back.
3. Click any edge on the rink, or any item in the element list, to adjust it in **Edit current element**. The ← and → keys step through the elements when you're not typing in a field.
4. **Settings** also holds the edge labels and dashes, the music and your saved sequences. The panel's sections open and close, and stay as you left them.
5. The **?** button at the end of the top row opens help: what the colours, arrows and symbols on the rink mean, and the mouse and keyboard controls.
6. Press **Play** to watch the sequence. Drag the scrubber to move through it. The rink and player stay in view while you scroll, and on wide screens the side panel scrolls on its own.

**Save**, under **Settings**, keeps a copy under the programme title; saving again with the same title updates it. Your current sequence and any sequences you save are kept in your browser only. Music files are played locally and never uploaded, so after a reload you add the file again (its start point is remembered). A shared link carries the sequence itself, plus the music's name and start point but not the file.

## Running it locally

Ice Mage is a single file. Open `index.html` in a browser, or serve the folder with any static web server.
