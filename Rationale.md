# <span style="color:blue">Behind the simulator</span>

<p align="center">
  <img src="https://github.com/smlacava/Bio-WISE/blob/main/biowise_logo.png" width="200" title="Performance">
</p>

Software-based detection of biometric presentation attacks is also called liveness detection, or anti-spoofing. In previous years, investigations on the PAD (presentation attack detection) and matching systems' embedding problem considered parallel and sequential combinations of PAD and matcher. However, performance degradation was highlighted after such embedding and, in order to assess if such integrated system is still effective for security applications, it would be necessary to evaluate how much is this degradation. While the sensor characteristic and material adopted are the main variables to evaluate a PAD system, the spoofing attack probability should be considered as well. For example, in consumer applications, such as sensors embedded into smartphones, vendors could hypothesize that presentation attacks are much less likely or not relevant than in high-security applications. Therefore, in order to investigate such embedding problem, it would be necessary to use a tool modeling the presentation attack probability would allow evaluating, for example, the impact of a specific type of attack (e.g., using a specific material for creating fake samples) and the sensor technology on the whole system’s ROC. Thanks to this tool, we would be able to decide for which operational points and conditions the given embedding is worthy to be implemented or not.

## <span style="color:blue">The simulator</span>

To this aim, [**Micheletto et al.**](https://ieeexplore.ieee.org/abstract/document/9579004) proposed a simulator based on the probabilistic modeling of relationships among variables at hand in the case of the sequential fusion of presentation attacks detector and matcher. This simulator takes as input the **ROC curves** of the matcher and the PAD. The output is the whole acceptance rate in its three [essential components: the genuine users one (**GAR**), the zero-effort attacks one (**FMR**), and the presentation attacks one (**IAPMR**)](https://www.sciencedirect.com/science/article/pii/S0031320308002458?casa_token=2Jnc-G0zbOUAAAAA:JcbtHm8DIK9tI06BAVL3MmTXHbe75hRaOB-z57qcO5xChu3ftxb9OIl9zGgVbqGEWguiZQs2). Two parameters are added: the **probability of a presentation attack** (**w** in our [**webapp**](https://livdet.pythonanywhere.com/), [which denotes the relative cost of presentation attacks with respect to zero-effort impostors](https://link.springer.com/chapter/10.1007/978-3-319-92627-8_20)) and the **PAD’s operational point** (**APCER ≤ p%** or **BPCER ≤ p%**). Using this simulator does not require implementing or replicate any PAD algorithm or matching system. This is also what a designer would prefer to do: take the vendors’ individual ROCs and explore the performance achievable according to some expected scenarios. Therefore, since a PAD is tailored over the specific sensor, the simulator helps the designer select the most appropriate technology for the final application’s security level.

<p align="center">
  <img src="https://github.com/smlacava/Bio-WISE/blob/main/simulator.png" width="800" title="Web App">
</p>

## <span style="color:blue">The model</span>

According to the proposed model, the **GFMR** (**Global False Match Rate**) of the integrated system is:

<p align="center">
<img src="https://latex.codecogs.com/svg.image?GFMR\begin{pmatrix}M,&space;F\end{pmatrix}&space;=&space;FMR\begin{pmatrix}M,&space;F\end{pmatrix}*\begin{pmatrix}1-w\end{pmatrix}&plus;IAPMR\begin{pmatrix}M,&space;F\end{pmatrix}*w" title="GFMR\begin{pmatrix}M, F\end{pmatrix} = FMR\begin{pmatrix}M, F\end{pmatrix}*\begin{pmatrix}1-w\end{pmatrix}+IAPMR\begin{pmatrix}M, F\end{pmatrix}*w" />
</p>

Where <img src="https://latex.codecogs.com/svg.latex?&space;M = s_{M} > s^*_{M}" title="M = s_{M} > s^*_{M}" /> is a boolean event which define if the access is granted to a certain user when the matching score <img src="https://latex.codecogs.com/svg.latex?&space;s_{M}" title="s_{M}" /> between the input image and the user’s claimed identity templates is over a given acceptance threshold <img src="https://latex.codecogs.com/svg.latex?&space;s^*_{M}" title="s^*_{M}" />, while <img src="https://latex.codecogs.com/svg.latex?&space;F = s_{F} > s^*_{F}" title="F = s_{F} > s^*_{F}" /> is another boolean event which defines if the liveness detector gives the classification of a certain input sample as alive when the liveness score <img src="https://latex.codecogs.com/svg.latex?&space;s_{F}" title="s_{F}" />, obtained by the analysis of the feature set extracted from the input image, is over a certain liveness threshold <img src="https://latex.codecogs.com/svg.latex?&space;s^*_{F}" title="s^*_{F}" />

Therefore, we included this simulator into a [webapp](https://livdet.pythonanywhere.com/), which allows users to use it without the need to reproduce such model, in an intuitive and straightforward way. 

Go to the other sections of the [**Wiki**](https://github.com/smlacava/Bio-WISE/wiki) for further information about the simulator.