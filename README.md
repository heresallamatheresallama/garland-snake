# Garland the snake

Garland is a snake. All Garland wants for Christmas is to be a garland.

Wind around a turning Christmas tree, collect the lights, climb to the star, and the whole tree lights up to a carol.

**[Play it here](https://heresallamatheresallama.github.io/garland-snake/)**, on a phone or a computer.

![Garland on a finished tree](screenshot.png)

## How to play

- **Touch:** swipe anywhere to turn. Tap to dash.
- **Keyboard:** arrow keys or WASD to turn. Space dashes. P or Escape pauses.
- A dash smashes baubles, snow and cobwebs, and shoos robins. Lights recharge it.
- Circle the whole tree without turning back for a full wrap, and chase golden lights before they fly off.
- The tree is round, so you can slither behind it and come out the other side.
- Run into yourself and you're tangled. It happens to every string of lights. Your red bow forgives the first one.
- Eat lights quickly to build a combo. Three of one colour in a row makes a sparkle, and for a moment you can slither through anything.
- Each tree has three stars: light it, don't get tangled, and be quick.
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
13. **The Yule Cat's return:** a boss. Dash into its paw while it rests.

After that, two twists share each tree. There's also a tree of the day, and **All night**, which never ends. Every ten lights the tree changes and you pick one of three treats, from magnet mittens to cosy slippers.

Finished trees join the forest on the hill. Progress is saved in your browser.

## Points and friends

Every run adds to your total, and your total sets your rank, from Twig to Garland legend. Missions pay extra, and ranks unlock hats.

There are leaderboards for All night and the tree of the day. Send a friend a challenge link and your score appears on their board as the one to beat. Everyone gets the same starting layout on the tree of the day. Scores live in your browser and travel only by those links, so there's no server and no sign-up.

## Run it

Open `index.html`. There's nothing to build. GitHub Pages serves the main branch as it is.

## How it works

- One HTML file, no libraries. Google Fonts is the only outside request.
- The tree is a cone projected by hand onto a 2D canvas. The board is a grid 20 columns around and 14 rows high.
- The music is Web Audio sine-wave bells. Each light you eat plays the next note of a carol, and a music box builds up behind it as the tree fills.
