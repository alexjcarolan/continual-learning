# Globally Induced Variational Continual Learning Model

A globally induced variational continual learning model, merging variational continual learning (recursive application of Bayesian inference over the model parameters of a Bayesian neural network) with a global inducing point variational inference method (inference of updated model parameters induced through global pseudo data points) and achieving improved results on the permuted MNIST problem compared to the original mean field variational continual learning model [1](https://arxiv.org/pdf/1710.10628).

<table>
  <tr align="center">
    <th width="100%">Accuracy</th>
  </tr>
  <tr align="center">
    <td><img src="plots/original_results.png" alt="Accuracy results graph" width="100%"></td>
  </tr>
</table>

<table>
  <tr align="center">
    <th width="33%">Evidence Lower Bound</th>
    <th width="33%">Logistic Loss</th>
    <th width="33%">Predictive Accuracy</th>
  </tr>
  <tr align="center">
    <td><img src="plots/original_evidence.png" alt="Evidence lower bound graph" width="100%"></td>
    <td><img src="plots/original_loss.png" alt="Logistic loss graph" width="100%"></td>
    <td><img src="plots/original_accuracy.png" alt="Predictive accuracy graph" width="100%"></td>
  </tr>
</table>
