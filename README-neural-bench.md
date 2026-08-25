# Neural Bench

A dense (fully-connected) neural network built entirely from scratch in vanilla JavaScript — forward pass, backpropagation, and three optimizers, with zero ML libraries and zero dependencies. Runs in a single HTML file in the browser: pick a dataset (or drop in your own CSV), shape the network, hit train, and watch the decision boundary move in real time.

**Live in one file, no build step, no backend.** Open `index.html` and it runs.

## What it does

- **Trains a real network live in the browser.** Every epoch runs the actual forward/backward pass client-side — this isn't a pre-baked visualization, the loss and accuracy curves are computed from live gradient descent as it happens.
- **Two ways to shape the network.** *Simple* mode: pick hidden-layer count, width, and activation with sliders. *Advanced* mode: size and set the activation of each layer independently, up to 8 layers.
- **Three optimizers implemented from the update rule up:** plain SGD, SGD with momentum, and Adam (with bias-corrected first/second moment estimates) — no autodiff library, every gradient is hand-derived and hand-coded per layer.
- **Five built-in 2D datasets** (spiral, concentric circles, two moons, XOR quadrants, three blobs) plus **arbitrary CSV upload** — pick any column as the target and any numeric columns as features, with automatic standardization (z-score) fit on the train split only.
- **Interactive decision-boundary field.** Click anywhere on the plot to probe the network's prediction at that point, with a live class-probability breakdown.
- **Network diagram you can inspect, not just admire.** Hover or click any neuron to recolor the decision-boundary field by that neuron's activation instead of the final prediction — a direct look at what each hidden unit has learned to respond to. Edge thickness and color encode weight magnitude and sign.
- **Full evaluation suite on a held-out test split:** live loss/accuracy curves (train vs. test), a confusion matrix, and per-class precision/recall/F1 — recomputed every epoch.
- **Save/load trained weights as JSON**, so a trained network can be exported and reloaded against matching data later.

## Why it's a portfolio piece, not just a demo

Everything a deep learning framework normally hides is implemented explicitly and readably:
- Manual forward pass with per-layer weight matrices as flat `Float64Array`s (no matrix library)
- Manual backpropagation: gradient of the loss w.r.t. every weight and bias, derived layer-by-layer via the chain rule, including activation derivatives for ReLU, Leaky ReLU, tanh, and sigmoid
- Categorical cross-entropy loss with a softmax output layer, numerically stabilized (max-subtraction trick before the exponential)
- He initialization for ReLU-family activations, Xavier-style for the rest
- A seeded PRNG (`mulberry32`) used everywhere randomness matters — dataset generation, weight init, batch shuffling — so any run is exactly reproducible from its seed
- Zero-allocation training loop: scratch buffers for activations/gradients are allocated once and reused every forward/backward pass, which matters because the decision-boundary field alone runs thousands of forward passes per redraw

## Stack

- **Vanilla JavaScript** (ES6 classes, typed arrays) — the entire network implementation (`Net` class): construction, forward, backprop, three optimizer update rules, evaluation, JSON serialization
- **HTML5 Canvas** — decision-boundary field, network diagram, and live loss/accuracy charts, all hand-drawn (no charting library)
- **No dependencies** — no TensorFlow.js, no D3, no build tooling; opens directly in a browser

## Try it

Open `index.html` in any modern browser. No install, no server required.

## Possible next steps

- Add convolutional layers to move beyond flat feature vectors toward image input.
- Add a "compare two runs" view (e.g. SGD vs. Adam side-by-side on the same seed) to make optimizer differences concrete rather than sequential.
- Export training history (not just weights) alongside the JSON save, for offline analysis of a run.
