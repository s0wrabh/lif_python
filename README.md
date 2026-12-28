# Build a spiking neuron in Python

![A simulated neuron climbing to threshold and firing](video/spiking.gif)

A beginner-friendly set of notebooks that builds a **leaky integrate-and-fire (LIF) neuron** from scratch, one small step at a time. Every step explains the idea, the maths and the code.

**You need:** a little Python (variables, `print` and a `for` loop).
**You don't need:** any neuroscience. The maths is explained in plain words, and the harder bits are marked **optional**.

## Start here

1. Open [00_start_here.ipynb](00_start_here.ipynb) for the idea and the maths.
2. Work through Part I, then Part II.
3. Prefer one long page? Everything is in [all_in_one.ipynb](all_in_one.ipynb).

## The idea in 30 seconds

A neuron is like a leaky bucket. Input fills it up, a leak drains it, and when it reaches a threshold it **fires** and starts again.

$$\tau \frac{dV}{dt} = (E_L - V) + R \cdot I$$

In words: **how fast the voltage changes = the leak + the input.** The first notebook explains every symbol.

In code:

```python
push = el - v + r * i          # leak + input
v = v + dt / tau * push        # move a small step

if v >= vth:                   # reached threshold?
    v = vr                     # spike, then reset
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

**[Download the video (MP4)](https://github.com/s0wrabh/lif_spike_python/raw/main/video/how_a_neuron_fires.mp4)**, then play it on your computer. (If it opens in your browser instead, right-click it and choose *Save video as*.) It's about 7 and a half minutes, with narration, and assumes no background.

- **First half:** how a neuron fires, from a leaky bucket to 500 spiking neurons
- **Second half:** the coding tools used in the notebooks, from loops and graphs to functions and classes

## Run it yourself

```
pip install -r requirements.txt
jupyter notebook
```

Or upload any notebook to [Google Colab](https://colab.research.google.com). Each one runs on its own. Run the cells from top to bottom, starting with the setup cell.

## Credits

- Exercises based on Neuromatch Academy's precourse: [LIF Neuron Part I](https://precourse.neuromatch.io/tutorials/W0D1_PythonWorkshop1/student/W0D1_Tutorial1.html) and [Part II](https://precourse.neuromatch.io/tutorials/W0D2_PythonWorkshop2/student/W0D2_Tutorial1.html), simplified here.
- Video generated with Claude Opus 5.6, using [Manim](https://www.manim.community/). Narration voice: [Kokoro](https://github.com/thewh1teagle/kokoro-onnx).
