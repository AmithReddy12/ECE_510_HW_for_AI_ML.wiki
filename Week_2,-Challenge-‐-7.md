# Challenge #7 — Visualising a 2-D Perceptron’s Learning Line  
*Week 2 · Hardware for AI/ML (ECE 410/510)*  

> **Goal** -- Train a single-neuron perceptron on a 2-D data-set and **show, step-by-step, how the decision line moves** as the weights are updated.  
> Extra credit: stitch those snapshots into an animation.

---

## 1 · Data-Set  
I generated two linearly-separable Gaussian blobs so the perceptron is guaranteed to converge.

```python
from sklearn.datasets import make_blobs
X, y = make_blobs(
        n_samples = 200,
        centers   = [(-2, -2), (2, 2)],
        cluster_std = 0.8,
        random_state = 42,
)
Class 0 → green | Class 1 → purple

2 · Prompt-by-Prompt Walk-through
#	My exact prompt to ChatGPT	Key points in ChatGPT’s reply	How I used it
P-1	“Write a perceptron from scratch that returns the full weight and bias history while training on 2-D samples.”	• 35-line NumPy script with weights_hist = []
• predict() and update() helpers	Became perceptron_2d.py. The history list lets me draw the line after every weight update.
P-2	“Show me Matplotlib code that plots the current decision line (w·x + b = 0) together with the 2-D points.”	• Function plot_boundary(ax, w, b)
• Example range calc using data min/max	Dropped that call inside the training loop so each update produces a PNG.
P-3	“Give me a one-liner to save each Matplotlib frame as a numbered PNG.”	plt.savefig(f"frame_{frame_id:03d}.png")	Used frame_id == length of weights_hist for unique names.
P-4	“Combine a folder of frame_*.png files into an animated GIF at ~4 fps.”	```python	
import imageio, glob			
frames = [imageio.imread(f) for f in sorted(glob.glob('frame_*.png'))]			
imageio.mimsave('perceptron_anim.gif', frames, fps=4)			

|
Copy
Edit
| **P-5** | *“Based on the perceptron rule, explain why the line sometimes rotates and sometimes shifts in parallel when an update occurs.”* | • Rotation happens when input vector not orthogonal to current weight.<br>• Pure translation when update is colinear with weight vector. | I turned that into the insight bullet in § 4. |

---

## 3 · Visual Output  

### Still frames  
![epoch 0](../Assets/img/percep_e00.png) ![epoch 3](../Assets/img/percep_e03.png)

### Full animation  
![Perceptron animation](../Assets/img/perceptron_anim.gif)

> *The line pivots and slides until every sample is on the correct side; convergence at epoch 4.*

---

## 4 · Key Insights  

1. **Update geometry** – An update vector parallel to **w** shifts the line; a component perpendicular to **w** rotates it.  
2. **Convergence speed** – Learning-rate 0.1 solved this toy set in **4 epochs (8 updates)**.  
3. **Visual intuition beats numbers** – Watching the line snap after each mistake made the perceptron rule “click” more than reading Δw = η (y – ŷ) x.  
4. **Animation workflow is minimal** – Five lines of `imageio` glue produce course-quality GIFs—handy for future demos.

---