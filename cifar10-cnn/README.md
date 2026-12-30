# CIFAR-10 image classification

Which objects does a small network confuse in 32 × 32 images? The [notebook](cifar10_cnn.ipynb) compares all ten classes and counts errors in both directions for each pair.

**The network classified 7,285 of 10,000 test images correctly (72.85%).** Macro F1 was 0.727. Cats and dogs accounted for 342 errors in the confusion matrix. The model labeled 175 cats as dogs and 167 dogs as cats.

## Evaluation

I held out 500 images per class from the training data. Random crops and horizontal flips apply only to the remaining 45,000 images. The 5,000 validation images determine which epoch to keep. The official 10,000 test images are evaluated once after reloading the selected weights.

The network has three convolution blocks and 683,274 trainable parameters. I used Adam, a cosine learning rate schedule and a batch size of 128 for eight epochs. Epoch 8 reached 73.20% validation accuracy.

The earlier 20-epoch run used test accuracy to select a checkpoint. That score is not directly comparable with this run.

## Run

Follow the [setup instructions](../README.md#running-a-project) in this folder. For a CPU-only installation on Linux, install the CPU wheels before installing the rest of the requirements.

```bash
python -m pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cpu
```

Torchvision downloads [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) into `data/`. For an offline run, place the extracted Python batches in `data/cifar-10-batches-py/`. The selected weights are saved locally as `best_model.pth`.

The saved run used a [mirror of the Python batches](https://github.com/alyonamoryakova/cifar-10-batches-py/tree/94e628565a4b499a755cdcfcc361d068489ed8b8). All six batch files and the class metadata matched the checksums in torchvision.
