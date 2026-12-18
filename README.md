# Khalil Aun · Interactive Portfolio

**[Visit the portfolio](https://khalilaun.github.io/Interactive-Portfolio/)** · [Résumé](https://khalilaun.github.io/Interactive-Portfolio/Khalil-Aun-Resume.pdf)

I build games in Unity and web tools in Python. In [Behind the code](https://khalilaun.github.io/Interactive-Portfolio/#code), move the slider to see how a camera rolls around a tunnel, a car drifts through a corner, or a defender tracks an opponent.

## Play the games

Use a desktop browser with a keyboard and WebGL 2 support. The first three games share a Unity build. Coin Rush 3D is available for macOS.

| Game | Controls | Project |
| --- | --- | --- |
| [Starwake](https://khalilaun.github.io/Interactive-Portfolio/play.html?game=starwake) | A/D to move, Space to jump, R to retry | [Code and Mac app](https://github.com/khalilaun/Starwake) |
| [Midnight Drift](https://khalilaun.github.io/Interactive-Portfolio/play.html?game=midnight) | W/S to accelerate and brake, A/D to steer, Space to drift | [Code and Mac app](https://github.com/khalilaun/Midnight-Drift) |
| [Skyline Hoops](https://khalilaun.github.io/Interactive-Portfolio/play.html?game=skyline) | WASD to move, Space to shoot or block, E to pass or switch | [Code and Mac app](https://github.com/khalilaun/Skyline-Hoops) |
| Coin Rush 3D | Collect ten coins in each woodland course before time runs out | [Code and Mac app](https://github.com/khalilaun/Coin-Rush-3D) |

## Run locally

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [localhost](http://127.0.0.1:8000/). Serve the site over HTTP so Unity can fetch its game files.

The homepage uses HTML, CSS, JavaScript and Three.js. Drag the initials to rotate them or focus the model and use the arrow keys. The pause control stops the background animation and rotation.
