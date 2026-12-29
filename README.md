# Snowman's Land

A puzzle game on ice. Once the snowman starts to slide, it doesn't stop until it hits a wall. Find a way to stop at the
flag, and collect the snowflakes on the way.

![Level 5: a snowman on a sheet of ice with walls, pools of water, three snowflakes and a flag](screenshot.png)

It has seven levels. It was first written in Processing, then ported to [p5.js](https://p5js.org/).

## Play

You need Python 3, or any other web server.

```sh
git clone https://github.com/liam-e/snowmans-land.git
cd snowmans-land/public_html/snowmans-land
python3 -m http.server 8080
```

Then open http://localhost:8080.

| Key | What it does |
| --- | --- |
| Arrow keys | Slide |
| R | Start the level again |
| Enter | Start the game, or go to the next level |

Sliding past the flag doesn't count: the snowman has to stop on it. Falling into water starts the level again.

## Layout

- `public_html/snowmans-land/`: the game. The levels are in `res/json/levels.json`.
- `processing/`: the original version

## Ideas

- Fit the game to the size of the window
- Generate levels
