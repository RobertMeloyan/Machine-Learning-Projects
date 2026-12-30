# CIFAR-10 image classification

The network correctly classified **7,866 of 10,000 images (78.66%)**. Extending training from 8 to 25 epochs improved test accuracy by 5.81 percentage points. The largest remaining confusion was between cats and dogs. There were 166 cats predicted as dogs and 116 dogs predicted as cats.

| Run | Selected epoch | Validation accuracy | Test accuracy | Macro F1 |
|---|---:|---:|---:|---:|
| Initial | 8 | 73.20% | 72.85% | 0.727 |
| Extended | 23 | 79.14% | 78.66% | 0.785 |

## How I compared the runs

I held out 500 images per class from the training data. Only the other 45,000 images receive random flips and crops. In each run, the 5,000 validation images determine which epoch to keep. Both runs report results on the same official test set.

The three-block CNN has 683,274 trainable parameters. The first eight epochs used Adam with an initial learning rate of 0.001. I reloaded the best weights and restarted Adam at 0.0007 for another 17 epochs. Both stages used cosine decay and batches of 128. The [notebook](cifar10_cnn.ipynb) includes the curves and the full confusion matrix.

## Run

Follow the [setup instructions](../README.md#running-a-project) in this folder. For a CPU-only installation on Linux, install the CPU wheels before installing the rest of the requirements.

```bash
python -m pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cpu
```

Torchvision downloads [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) into `data/`. For an offline run, place the extracted Python batches in `data/cifar-10-batches-py/`. The selected weights are saved locally as `best_model.pth`.

The saved run used a [mirror of the Python batches](https://github.com/alyonamoryakova/cifar-10-batches-py/tree/94e628565a4b499a755cdcfcc361d068489ed8b8). All six batch files and the class metadata matched the checksums in torchvision.
