# Build a spiking neuron in Python

![A simulated neuron climbing to threshold and firing](video/spiking.gif)

*The tall spikes are drawn on to make them easy to see. The model itself only resets.*

I'm learning Python for neuroscience, and these are my notes. They build a **leaky integrate-and-fire (LIF) neuron** from scratch, one small step at a time. They follow Neuromatch Academy's two LIF tutorials, exercise by exercise, with the maths where it's needed, and the places where I got stuck.

**You need:** a little Python (variables, `print` and a `for` loop).

**You don't need:** any neuroscience. The harder maths is marked **optional**.

## Start here

1. Open [00_start_here.ipynb](00_start_here.ipynb) for the idea.
2. Work through Part I, then Part II.
3. Prefer one long page? Everything is in [all_in_one.ipynb](all_in_one.ipynb).

You can read the notebooks here on GitHub. To change the code and run it, see [How to run them](#how-to-run-them).

## The idea in 30 seconds

A neuron is like a leaky bucket. Input fills it up and a leak drains it. When it reaches a certain level, it **fires** and starts again.

Don't worry if the next two bits look strange. The notebooks explain every symbol as you go.

$$\tau \frac{dV}{dt} = (E_L - V) + R \cdot I$$

In words: **how fast the voltage changes depends on the leak plus the input.** In code:

```python
push = el - v + r * i          # leak + input
v = v + dt / tau * push        # move a small step

if v >= vth:                   # reached the threshold?
    v = vr                     # fire: drop to the reset voltage
```

## Part I: building the neuron

| # | Exercise |
|---|---|
| 1 | [Set up the parameters](part1/01_parameters.ipynb) |
| 2 | [Simulate an input current](part1/02_input_current.ipynb) |
| 3 | [Print neat numbers](part1/03_neat_printing.ipynb) |
| 4 | [Simulate the membrane potential](part1/04_membrane_potential.ipynb) |
| 5 | [Plot the input current](part1/05_plot_current.ipynb) |
| 6 | [Plot the membrane potential](part1/06_plot_voltage.ipynb) |
| 7 | [Add random input](part1/07_random_input.ipynb) |
| 8 | [Simulate 50 neurons](part1/08_fifty_neurons.ipynb) |
| 9 | [Plot the sample mean](part1/09_sample_mean.ipynb) |
| 10 | [Plot the standard deviation](part1/10_sample_sd.ipynb) |
| 11 | [Rewrite it with NumPy](part1/11_numpy_arrays.ipynb) |
| 12 | [Loop with enumerate](part1/12_enumerate.ipynb) |
| 13 | [50 neurons in one table](part1/13_two_d_arrays.ipynb) |
| 14 | [Mean and SD with NumPy](part1/14_mean_sd_numpy.ipynb) |

## Part II: making it spike

| # | Exercise |
|---|---|
| 1 | [Plot a histogram](part2/01_histogram.ipynb) |
| 2 | [Make the neuron spike](part2/02_spikes.ipynb) |
| 3 | [Boolean indexing](part2/03_boolean_indexing.ipynb) |
| 4 | [A binary raster plot](part2/04_binary_raster.ipynb) |
| 5 | [The refractory period](part2/05_refractory_period.ipynb) |
| 6 | [Tidy up with functions](part2/06_functions.ipynb) |
| 7 | [Bundle it into a class](part2/07_classes.ipynb) |

## The video

[![Download the video](video/preview.png)](https://github.com/s0wrabh/lif_spike_python/raw/main/video/how_a_neuron_fires.mp4)

**[Download the video (MP4, 23 MB)](https://github.com/s0wrabh/lif_spike_python/raw/main/video/how_a_neuron_fires.mp4)**, then play it on your computer. (If it opens in your browser instead, right-click it and choose *Save video as*.) It's about 8 and a half minutes long, with narration, and assumes no background.

- **First half:** how a neuron fires, from a leaky bucket to 500 spiking neurons
- **Second half:** the coding tools used in the notebooks, from loops and graphs to functions and classes

## How to run them

**Easiest: Google Colab.** Nothing to install, but you need a Google account.

1. On this page, click **Code**, then **Download ZIP**, and unzip it.
2. Go to [colab.research.google.com](https://colab.research.google.com) and upload `00_start_here.ipynb`.
3. Click the first grey box of code and press **Shift + Enter**. Keep going down the page, in order.

Each notebook runs on its own, so you can upload any of them. Always run the setup cell first.

**On your own computer:**

1. Install [Python 3](https://www.python.org/downloads/).
2. Download and unzip this repo, then open a terminal in that folder.
3. Type these four lines, one at a time:

```
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m notebook
```

On a Mac or Linux, use `python3 -m venv .venv` for the first line and `source .venv/bin/activate` for the second. A page opens in your browser after the last line. Click `00_start_here.ipynb`.

## Found a mistake?

I'm still learning, so there may be some. Please open an [issue](https://github.com/s0wrabh/lif_spike_python/issues) and tell me.

## Credits

- **Exercises:** adapted from Neuromatch Academy's precourse, [LIF Neuron Part I](https://precourse.neuromatch.io/tutorials/W0D1_PythonWorkshop1/student/W0D1_Tutorial1.html) and [Part II](https://precourse.neuromatch.io/tutorials/W0D2_PythonWorkshop2/student/W0D2_Tutorial1.html), by Marco Brigham and the [CCNSS](https://www.ccnss.org/) team, used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The explanations are rewritten and the code is simplified. Neuromatch hasn't reviewed or endorsed this.
- **Video:** Video generated with Claude Opus 5.6, using [Manim](https://www.manim.community/). Narration voice: [Kokoro](https://github.com/thewh1teagle/kokoro-onnx).

## Licence

Notebooks and video © 2026 Sowrabh Shetty, shared under [CC BY 4.0](LICENSE). You can use and change them if you give credit. The parts adapted from Neuromatch stay credited to Neuromatch.
