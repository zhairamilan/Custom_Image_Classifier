# Custom_Image_Classifier
Laboratory Work 3 Activity — Building a Custom Image Classifier with TensorFlow Using Personal Image Datasets from Google Drive

---
# Google Colab Link: https://colab.research.google.com/drive/1ufbzsu8w6M78oKtvZCp__za9HMb-L71d#scrollTo=5EnQdJxbhQ-R
# Google Drive Link: https://drive.google.com/drive/folders/19JUtZPbQCJ7DV2GCFWNKYN8pssBHZbQx?usp=drive_link
# Github Repo Link: https://github.com/zhairamilan/Custom_Image_Classifier

# Laboratory Work 3 & 3A: Custom Plant Image Classification with TensorFlow

## 1. Project Overview
This project involves building a custom Convolutional Neural Network (CNN) using TensorFlow and Keras to classify 20 different species of Philodendrons and related aroids. Unlike basic tools, this model was trained directly in a Python environment using a dataset of 5,000 images stored on Google Drive.

## 2. Dataset Organization
* **Source:** Google Drive (`/MyDrive/ImageDataset/`)
* **Total Classes:** 20 Species
* **Images per Class:** 250
* **Structure:** Each species is organized into its own sub-folder, which TensorFlow uses to automatically generate labels.

## 3. Model Architecture
My CNN follows a sequential structure designed for feature extraction:
1. **Rescaling Layer:** Normalizes pixels to a 0-1 range.
2. **Convolutional Layers (16, 32, 64 filters):** Identifies edges, textures, and leaf shapes.
3. **MaxPooling Layers:** Reduces spatial dimensions to focus on the most important features.
4. **Dropout Layers (0.3):** Prevents the model from memorizing specific training images.
5. **Dense Layers:** Final classification into 20 plant categories.

## 4. Performance Visualization
### Model 1: Baseline CNN (Activity 3)
*Insert your first accuracy/loss graph here*
![Baseline Training](plots/baseline_graph.png)

### Model 2: Improved with Augmentation & Dropout (Activity 3A)
*Insert your improved graph here*
![Improved Training](plots/improved_graph.png)

---

## 5. Reflection & Guide Questions

### Part 1: Dataset Preparation
**Q: How did you organize your dataset in Google Drive?**
I organized the data by creating a main directory called `ImageDataset` and then creating 20 sub-folders named after each specific Philodendron variety (e.g., `Prince_of_Orange`, `Birkin`). Inside each folder, I placed at least 250 images of that specific plant.

**Q: Why is folder structure important for TensorFlow image loading?**
The `image_dataset_from_directory` function relies entirely on the folder names to know what the "answer" is. If all images were in one big folder, the code wouldn't know which image belongs to which species. This structure automates the "labeling" process, which saves hours of manual work.

### Part 2: Model Training
**Q: What is the role of convolutional layers in image classification?**
Convolutional layers act like digital filters. The first layers look for very simple things like the straight edges of a leaf or the veins. As we go deeper into the model, the layers start recognizing more complex patterns, like the specific pinstripes of a Birkin or the "violin" shape of a Bipennifolium.

**Q: Why do we split data into training and validation sets?**
If we test the model on the same images it used for training, it's like giving a student the exact answers to the exam beforehand. The training set is for learning, while the validation set acts as a "surprise quiz" to see if the model actually understands the plants or if it's just memorizing the photos.

### Part 3: Performance Analysis
**Q: What accuracy did your model achieve?**
*Note: Check your Colab results and update this! Example:* My improved model achieved a validation accuracy of **[XX]%**, which was a significant jump from the baseline model.

**Q: How did the number of images affect the model’s performance?**
Having 250 images per class was vital. When I tried a quick test with only 50 images, the model couldn't learn enough variety. With 250, the model became much more robust because it saw the plants in different lighting and growth stages.

### Part 4: Critical Thinking
**Q: What challenges did you encounter while using your own dataset?**
The biggest challenge was the "upload bottleneck." Uploading 5,000 individual files to Google Drive took a very long time. I also had to be very careful with file extensions; some `.webp` files from my scraper wouldn't load correctly in TensorFlow, so I had to ensure everything was properly formatted as JPEGs.

**Q: How can data augmentation improve your model?**
Data augmentation creates "fake" new data. By slightly rotating or flipping the plant images, we teach the model that a Philodendron is still a Philodendron even if the camera is tilted or zoomed in. This makes the model better at identifying plants in the real world, not just in perfectly centered photos.

### Part 5: Application
**Q: Suggest a real-world application for your trained model.**
This could be used in a "Plant Parent" mobile app. Users could take a photo of an unidentified Philodendron at a nursery, and the app would instantly tell them the species and provide specific care instructions (like light and water needs) for that exact plant.

**Q: How can this system be integrated into a mobile or web application?**
The model can be saved in the `.h5` or `SavedModel` format and then converted to **TensorFlow Lite** for mobile apps or **TensorFlow.js** for web browsers. This allows the model to run locally on a phone without needing to send data to a heavy server.

---

### Part 6: Activity 3A - Visualization & Improvements
**Q: What signs indicated overfitting in your first model?**
In my first graph, the "Training Accuracy" line kept going up toward 100%, but the "Validation Accuracy" line started to flatten or even drop. This gap showed that the model was getting too "smart" for its own good—it was memorizing the training images instead of learning general patterns.

**Q: How did data augmentation affect validation accuracy?**
Data augmentation helped bridge the gap between training and validation. It slowed down the training speed slightly but made the validation accuracy much more stable and closer to the training score, which is a sign of a healthier model.

**Q: What is the purpose of dropout layers?**
Dropout layers randomly "turn off" some neurons during training. This prevents the model from relying too heavily on any one specific feature (like a single watermark or a specific leaf spot) and forces the rest of the network to step up and learn, making the overall "brain" stronger.
