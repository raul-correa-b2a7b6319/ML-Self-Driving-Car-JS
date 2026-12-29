# Self-Driving Car in JavaScript

A 2D car that learns to drive through traffic with a small neural network, written in plain JavaScript with no libraries.

I built it by following [Radu Mariescu-Istodor's Self-Driving Car course](https://www.youtube.com/playlist?list=PLB0Tybl0UNfYoJE7ZwsBQoDIG4YN9ptyY). The design and code come from the course, and his original is at [gniziemazity/self-driving-car](https://github.com/gniziemazity/self-driving-car).

## Demo

In this video I walk through my favorite parts of the program.

[![Watch the walkthrough](https://img.youtube.com/vi/DF9A-CowS_U/0.jpg)](https://youtu.be/DF9A-CowS_U)

## How it works

1. **Sensing:** the car casts five rays ahead and measures how close the road edges and other cars are.
2. **Deciding:** those five readings go through a neural network with one hidden layer of six neurons. Its four outputs are forward, left, right and reverse.
3. **Learning:** there is no training data. Each run makes copies of the best saved network with small random changes, and you keep the one that drives farthest.

The right side of the screen draws the network live, so you can see which connections fire as the car drives.

## Run it

```bash
git clone https://github.com/raul-correa-b2a7b6319/ML-Self-Driving-Car-JS.git
cd ML-Self-Driving-Car-JS
```

Then open `Self-Driving Car Machine Learning/index.html` in your browser. There is nothing to install.

## Train it

1. In `main.js`, change `N` from `1` to `100` to drive 100 cars at once.
2. Reload the page. When a car does well, press 💾 to save its network in your browser.
3. Reload again to start from that network, and repeat.
4. Press 🗑️ to forget the saved network and start over.

To drive with the arrow keys, change `"AI"` to `"KEYS"` in the `generateCars` function in `main.js`.

## Files

| File | What it does |
| --- | --- |
| `main.js` | Sets up the road, traffic and cars, and runs the animation |
| `car.js` | Movement, steering and crash detection |
| `sensor.js` | The rays that measure distance |
| `network.js` | The neural network and its random changes |
| `visualizer.js` | Draws the network |
| `road.js` | Lanes and borders |
| `controls.js` | Keyboard, traffic and AI controls |
| `utils.js` | Shared geometry helpers |

## License

MIT, copyright Radu Mariescu-Istodor. See [LICENSE](LICENSE).
