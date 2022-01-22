# <span style="color:blue">The Webapp</span>

The simulator allows investigating the performance of a matcher and PAD, separately and then fused into the selected scenario, by taking as input the individual ROC (Receiver Operating Characteristic) curves, and provides the ROC of their fusion according to two parameters:
- The prior probability of being attacked by spoofs **w**
- The specific operational point chosen for the PAD, set by **APCER ≤ p%** or **BPCER ≤ p%**

<p align="center">
  <img src="https://github.com/smlacava/wapp/blob/main/simulator.png" width="800" title="simulator">
</p>

To use the simulator, we provided a [web application](https://livdet.pythonanywhere.com/), which performs such fusion by simply selecting the setting in terms of attack probability (**w**) and operational point for the PAD (**APCER ≤ p%** or **BPCER ≤ p%**), and the input data related to both matcher and PAD through a **csv** file.

<p align="center">
  <img src="https://github.com/smlacava/wapp/blob/main/performance.png" width="800" title="Performance">
</p>


Go to the [**Wiki**](https://github.com/smlacava/wapp/wiki) for further information about the simulator.
	        