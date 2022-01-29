# <span style="color:blue">Performance analysis</span>

The evaluation of a biometric matcher and a PAD (presentation attack detector), as well as their fusion, is based on a series of metrics that define their effectiveness from different points of view. In particular, the simulator considers their **Receiver Operating Characteristics (ROC) curves**, and the metrics behind them, in order to evaluate them in a quantitative way. A ROC (Receiver Operating Characteristic) curve is a graphical plot that illustrates the discriminative capability of a classification system at various threshold settings. The simulator considers the ROC curves related to the **Genuine Positive Rate** (**GPR**) values at different **False Positive Rate** (**FPR**) values, computed through the same decision thresholds. 

<p align="center">
  <img src="https://github.com/smlacava/wapp/blob/main/ROC.png" width="400" title="ROC curve">
</p>

The FPR is represented by different names, depending on the considered system (matcher, PAD, or the integration between them), but always represents the proportion of erroneous attempts (either malicious or not) incorrectly accepted by the system. For example, how many times fingerprints which do not belong to the aimed identity are attributed to such ID in a fingerprint verification system, or how many times a PAD considered fake fingerprints as live ones.

Similarly, the GPR represents the proportion of genuine (i.e., correct) attempts that are accepted by the system with respect to the total number of genuine attempts.

In order to ease the comprehension, let's analyze the following example. Here, we evaluate FPR and GPR at different thresholds (i.e., 0.1, 0.5, and 0.9), taking into account that the score estimated for the single sample must be strictly higher than such value in order to be considered as positive (predicted ID=1). Therefore, we plot these values on a Cartesian plane, where the x-axis represents the FPR values while the y-axis represents the GPR ones, in order to show the resulting ROC curve.

<p align="center">
  <img src="https://github.com/smlacava/wapp/blob/main/FPR.png" width="1000" title="Example">
</p>

These metrics have different names based on the considered system (matcher, PAD, or the fusion between them) and on the different property which is analyzed. Therefore, in the following paragraphs, we introduced them by following the ISO terminology (ISO/IEC 30107 and ISO/IEC 19989).

## <span style="color:blue">Matcher-related terminology</span>

## <span style="color:blue">PAD-related terminology</span>

## <span style="color:blue">Integration performance</span>

## <span style="color:blue">Other metrics</span>
CM, EER, AUC

Go to the [**Wiki**](https://github.com/smlacava/wapp/wiki) for further information about the simulator and the webapp.