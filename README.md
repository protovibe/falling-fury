# Falling Fury

A self-contained canvas arcade shooter. Dodge falling hazards, shoot targets, and survive as long as possible while tracking your score and remaining lives.

![Falling Fury gameplay](screenshot.png)

## Run locally

No dependencies or build step are required. From the repository root, run:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/> in a browser. You can also open `index.html` directly.

## Play

Select **Play** to start. Move with the mouse, touch, or arrow keys; shoot by clicking, tapping, or pressing **Space**. After losing all three lives, select **Play Again** to restart.

## Project structure

`index.html` contains the page, styles, canvas drawing, and game logic; there are no external packages.
