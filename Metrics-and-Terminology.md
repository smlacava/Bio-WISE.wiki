# <span style="color:blue">Performance analysis</span>

The evaluation of a biometric matcher and a PAD (presentation attack detector), as well as their fusion, is based on a series of metrics that define their effectiveness from different points of view. In particular, the simulator considers their **Receiver Operating Characteristics (ROC) curves**, and the metrics behind them, in order to evaluate them in a quantitative way. A ROC (Receiver Operating Characteristic) curve is a graphical plot that illustrates the discriminative capability of a classification system at various threshold settings. The simulator considers the ROC curves related to the **Genuine Positive Rate** (**GPR**) values at different **False Positive Rate** (**FPR**) values, computed through the same decision thresholds. 

<p align="center">
  <img src="https://github.com/smlacava/wapp/blob/main/ROC.png" width="400" title="ROC curve">
</p>

The FPR is represented by different names, depending on the considered system (matcher, PAD, or the integration between them), but always represents the proportion of erroneous attempts (either malicious or not) incorrectly accepted by the system. For example, how many times fingerprints which do not belong to the aimed identity are attributed to such ID in a fingerprint verification system, or how many times a PAD considered fake fingerprints as live ones.

Similarly, the GPR represents the proportion of genuine (i.e., correct) attempts which are accepted by the system with respect to the total number of genuine attempts.



## <span style="color:blue">Matcher-related terminology</span>

## <span style="color:blue">PAD-related terminology</span>

## <span style="color:blue">Integration performance</span>

## <span style="color:blue">Other metrics</span>
CM, EER, AUC

Go to the [**Wiki**](https://github.com/smlacava/wapp/wiki) for further information about the simulator and the webapp.