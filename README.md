# TVGG_vs_ResNet
Build my own TinyVGG model and compared its results with ResNet50 model from ``torchvision.models``

### This project was created using **Python** and **PyTorch**. For this project I chose to use Caltech101 dataset from ``torchvision.datasets``. 
You can find all the necessary information about the Caltech101 here: https://docs.pytorch.org/vision/stable/generated/torchvision.datasets.Caltech101.html#torchvision.datasets.Caltech101

#### Main idea:
The main idea of this project is to create my own Computer Vision model and then compared it to the already pretrained model. The main metrics used to compare both models are accuracy and cross-entropy loss. Additionally, precision, recall and F1-score are used to evaluate class-wise classification performance.


### Main points in the notebook:
* Downloading all the neccessary packages
* Creating new directories and downloading a Caltech101 dataset
* Splitting the Caltech101 dataset into train and test datasets
* Creating ImageFolders and applying basic transformations
* Creating DataLoaders
* Building TinyVGG model
* Downloading ResNet50 model and its weights
* Creating ``train_step`` and ``test_step`` functions
* Creating ``train_and_eval_model`` function
* Training both models
* Plotting the results

### Results of the experiment:
After training, validating and testing both models I got the next results for them:
| Model | Train acc. | Validation acc. | Train Loss | Validation Loss |
|---|:---:|:---:|:---:|:---:|
|TVGG| 92%| 63%| 0.2574| 2.3796|
|ResNet50| 99.4%| 94%| 0.0463| 0.2030|

### Interpratation of the results:
TinyVGG, trained from scratch, reached 63% test accuracy. The gap between train (92%) and validation (65%) accuracy indicates overfitting, most likely because the dataset is small for 101 classes. It is also imbalanced: the 6 largest classes make up 34% of the training data. ResNet50 with a frozen pretrained backbone and a new classifier reached 94%, showing the benefit of transfer learning.

### Programming language:
* Python
### Packeges and libraries:
* torch (2.14.1+cu130)
* torchvision (0.29.1+cu130)
* matplotlib.pyplot; seaborn (0.13.2)
* numpy (2.4.6); random
* shutil
* Pillow
* os
* scikit-learn
* tqdm (optional, remove from the code if needed)

 
### Setup:
Install the dependencies:

```bash
pip install torch torchvision matplotlib seaborn numpy pillow scikit-learn tqdm jupyter
```

Then run the notebook. A **GPU** is recommended. The dataset is downloaded to `/data/caltech` (change `ROOT` if needed). The `train` and `test` folders are recreated on every run.

> [!Important]
> **Do note:** that a Caltech101 dataset will be downloaded to your main driver with a ROOT path when you first start a notebook.
