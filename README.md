<h1 align="center">Dog Breed Classifier 🐶</h1>

[![MasterHead](https://www.racoesreis.com.br/wordpress/wp-content/uploads/imagem_do_post-105.jpg)]()

# About the project
This project uses Python, TensorFlow, Keras and scikit-learn to train a deep learning model that identifies a dog's breed from a photo.

The model recognizes 16 breeds:
- Beagle
- Boxer
- Chihuahua
- Corgi
- Dachshund
- French Bulldog
- German Shepherd
- Golden Retriever
- Husky
- Pomeranian
- Poodle
- Pug
- Rottweiler
- Shiba Inu
- Shih-tzu
- Yorkshire Terrier

# Building the dataset
The dataset started as a combination of two Kaggle datasets.

The first one is "[23 Pet Breeds Image Classification](https://www.kaggle.com/datasets/aseemdandgaval/23-pet-breeds-image-classification)":

![Sample of the first dataset](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/a915908a-e59f-4f47-891c-26f918077090)

It has 15 dog breeds and 8 cat breeds, with 170 images each. I kept only the dogs and merged them with the second one, "[Dog's Breed Dataset](https://www.kaggle.com/datasets/yapwh1208/dogs-breed-dataset)":

![Sample of the second dataset](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/94d92606-38a5-405e-b6be-79eacc93b5f5)

It covers 5 breeds that were already in the first dataset, so it added more images for them. Together, the two gave me 15 breeds and 2,649 images.

Later, to improve the results, I collected 2,386 more images from the web and added one new breed. The final dataset has `16 breeds and 5,035 images`.

![Number of images per breed](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/3745d392-b59f-49c2-b178-ec57ceddb8e5)

# Training the model
## First version
The first version used the initial dataset, with `15 breeds and 2,649 images`. The images were resized, normalized and split into training, validation and test sets. With transfer learning on `InceptionV3`, accuracy was `99% in training, 97% in validation and 94% in test`.

Confusion matrix:

![Confusion matrix of the first version](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/163a3476-d3a5-4a65-afdc-dc6966dc648a)

## Final version
The first model did much worse on photos taken with a phone. To make it work better on everyday photos, I added more images to the dataset and used data augmentation in training. Then I compared three pre-trained models:

| Model | Training | Validation | Test |
|---|---|---|---|
| VGG16 | 92% | 77% | 74% |
| Xception | 93% | 95% | 93% |
| **InceptionV3** | **92%** | **96%** | **95%** |

`InceptionV3` had the best result. Confusion matrix:

![Confusion matrix of the final version](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/29cd8875-6f7f-4eae-ba45-10b68243cc36)

# Testing on everyday phone photos
I took 38 phone photos of two dogs to see how the model does outside the dataset.

## Charlote, a Shih-tzu: `92%` accuracy on 28 photos

![Predictions for Charlote](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/d164cb1b-14d5-4248-bf13-b2aff9c4d12e)

## Aruska, a German Shepherd: `90%` accuracy on 10 photos

![Predictions for Aruska](https://github.com/VitorEduardoLimaKenor/Dog-Breeds-Classifier/assets/139798373/d9133961-70b1-4181-a657-0c4df1589d18)
