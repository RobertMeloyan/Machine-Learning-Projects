# CIFAR-10 image classification

**[Open the notebook](cifar10_cnn.ipynb)** · [All projects](../README.md)

Was it worth training past eight epochs? The longer run classified **581 more images correctly** on the same 10,000 test images.

| Epochs trained | Best epoch | Validation accuracy | Test accuracy | Macro F1 |
|---|---:|---:|---:|---:|
| 8 | 8 | 73.20% | 72.85% | 0.727 |
| 25 | 23 | 79.14% | 78.66% | 0.785 |

I used 45,000 images for training and 5,000 to select the best epoch. After epoch 8, I reloaded the weights and restarted Adam at a lower learning rate. Epoch 23 performed best on validation.

Cats and dogs were still the hardest pair to separate. The number of mix-ups between them fell from 342 to 282.

**Data.** Torchvision downloads [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html). For the saved run, I checked all seven files from a [public mirror](https://github.com/alyonamoryakova/cifar-10-batches-py/tree/94e628565a4b499a755cdcfcc361d068489ed8b8) against torchvision's checksums.

**Run it.** Install the [dependencies](requirements.txt) with `python -m pip install -r requirements.txt`. Open `cifar10_cnn.ipynb` in Jupyter or VS Code and choose **Run All**. The notebook saves the selected weights in `best_model.pth`.
