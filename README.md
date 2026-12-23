# Garland the snake

Garland is a snake. All Garland wants for Christmas is to be a garland.

Wind around a turning Christmas tree, collect the lights, climb to the star, and the whole tree lights up to Jingle Bells.

![Garland on a finished tree](screenshot.png)

## How to play

- **Touch:** swipe anywhere to turn.
- **Keyboard:** arrow keys or WASD to turn. P, Escape or Space pauses.
- The tree is round, so you can slither behind it and come out the other side.
- Run into yourself and you're tangled. It happens to every string of lights.
- Santa's sleigh drops presents: cocoa slows time, gingerbread lets you slither through anything.
- A pickle is hidden on every numbered tree. Each one you find unlocks a new jumper for Garland.

## The trees

1. **First tree:** just you and the lights.
2. **Robin tree:** bump a robin and it takes a light.
3. **Windy tree:** the lights keep blowing away.
4. **Cracker tree:** every bang swaps your head and tail.
5. **Candle tree:** the power's out.
6. **Cobweb tree:** lucky in Ukraine, sticky everywhere.
7. **Bauble tree:** every light leaves a glass bauble in your way.
8. **Tinsel tree:** another snake wants the job.
9. **Yule Cat tree:** Iceland's giant cat takes a swipe at your row.
10. **Snowfall tree:** look up.
11. **Wreath tree:** in one wreath, out of the other.
12. **Upside-down tree:** the star is at the bottom.

After that, two twists share each tree. There's also a tree of the day, and **All night**, which never ends and changes every ten lights.

Finished trees join the forest on the hill. Progress is saved in your browser.

## Run it

Open `index.html`. There's nothing to build.

To put it online, go to Settings > Pages and deploy from the root of the main branch.

## How it works

- One HTML file, no libraries. Google Fonts is the only outside request.
- The tree is a cone projected by hand onto a 2D canvas. The board is a grid 20 columns around and 14 rows high.
- The music is Web Audio sine-wave bells. Each light you eat plays the next note of Jingle Bells.
