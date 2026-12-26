# Deep ANN vs CNN: Experimental Comparison

## 1. Objective

Compare a Deep Artificial Neural Network (ANN) and a Convolutional Neural Network (CNN) on the Fashion-MNIST image-classification task.

The comparison focuses on test accuracy, test loss, and trainable parameter count.

## 2. Dataset and task

Fashion-MNIST contains 28 × 28 grayscale images across 10 clothing categories. The project uses the same dataset for both model approaches.

> Reproducibility note: record the exact train/validation/test split, random seed, preprocessing steps, batch size, optimizer, learning rate, epoch budget, and callbacks in the experiment notebook. The available result summary does not specify all of these settings.

## 3. Reported results

| Metric | Deep ANN | CNN |
|---|---:|---:|
| Test accuracy | 89.02% | 92.58% |
| Test loss | 0.310 | 0.325 |
| Parameters | 567,000 | 424,810 |

The CNN achieved an accuracy improvement of **3.56 percentage points** over the ANN.

The CNN used **142,190 fewer parameters**, approximately **25.08% fewer** than the ANN.

## 4. Interpretation

### Accuracy

The CNN obtained higher test accuracy in this experiment. This is consistent with the usefulness of convolutional layers for image data: local receptive fields and shared filters can learn spatial patterns such as edges, textures, and shapes.

This result is evidence about these two trained models on this experiment; it does not establish that every CNN will outperform every ANN.

### Test loss

The ANN's reported test loss (0.310) is lower than the CNN's (0.325), even though its accuracy is lower.

This is not contradictory. Accuracy measures whether the highest-probability class is correct. Cross-entropy loss also accounts for the confidence assigned to the true class. A model can classify more examples correctly while making a smaller number of highly confident errors that increase its average loss.

The loss values should be compared only if both were computed on the same held-out test examples, with the same loss definition and label representation.

### Parameter count

The CNN has 25.08% fewer parameters than the ANN while achieving higher accuracy in the reported run. This suggests better parameter efficiency for this particular architecture comparison.

Parameter count alone does not measure total computational cost. Training time, inference latency, memory use, and model size should also be measured before making deployment conclusions.

## 5. Scientific limitations

These results are from the reported experiment and should be treated as an initial comparison, not a definitive benchmark.

Potential limitations include:

- The exact architecture definitions and complete training configurations must be recorded to make the comparison reproducible.
- A single run does not show how sensitive the results are to random initialization or data-order variation.
- Different architectures may have different optimization behaviour, so the result cannot isolate one architectural factor unless the experiment is controlled for it.
- The loss comparison requires confirmation that both values use the same test set and loss calculation.

## 6. Recommended follow-up experiments

1. Repeat both experiments with multiple fixed random seeds and report mean ± standard deviation.
2. Keep the data split and evaluation procedure identical.
3. Record training time, inference latency, model size, and peak memory use.
4. Compare per-class precision, recall, and F1-score, alongside confusion matrices.
5. Inspect learning curves to understand convergence and overfitting.
6. Run controlled CNN ablations, changing one major design choice at a time.

## 7. Conclusion

In the reported Fashion-MNIST experiment, the CNN achieved higher test accuracy with fewer parameters, while the ANN achieved slightly lower test loss. The findings illustrate why model evaluation should consider multiple metrics rather than accuracy alone.

The next stage is to improve reproducibility and investigate CNN design choices through controlled experiments.
