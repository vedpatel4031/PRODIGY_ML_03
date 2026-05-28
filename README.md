# 🐱🐶 Cats vs Dogs — SVM Image Classifier

A machine learning project that classifies images of cats and dogs using Support Vector Machine (SVM) with HOG features and PCA dimensionality reduction.

---

## 📊 Results

| Metric | Score |
|---|---|
| **Accuracy** | **73.00%** |
| Cat Precision | 74% |
| Dog Precision | 72% |
| Cat Recall | 70% |
| Dog Recall | 76% |

---

## 📁 Project Structure

```
prodigy_ml_03/
├── data/
│   └── petImages/
│       ├── Cat/        # 12,499 cat images
│       └── Dog/        # 12,499 dog images
├── svm_classifier.py   # Main code
├── confusion_matrix.png
├── pca_variance.png
├── sample_predictions.png
└── README.md
```

---

## 🗂️ Dataset

- **Name:** Dogs vs Cats
- **Source:** [Kaggle — Microsoft](https://www.kaggle.com/c/dogs-vs-cats/data)
- **Total Images:** 24,998 (12,499 cats + 12,499 dogs)
- **Used for training:** 2,000 cats + 2,000 dogs (4,000 total)

---

## ⚙️ Tech Stack

| Library | Purpose |
|---|---|
| Python 3.14 | Programming language |
| OpenCV (cv2) | Image reading and resizing |
| scikit-learn | SVM, PCA, metrics |
| scikit-image | HOG feature extraction |
| NumPy | Array operations |
| Matplotlib | Visualization |
| Seaborn | Confusion matrix heatmap |
| tqdm | Progress bars |

---

## 🔬 Approach

### 1. Data Preprocessing
- Images resized to **128×128 pixels**
- Converted to **grayscale** (reduces features, speeds up training)
- Pixel values normalized from `[0, 255]` → `[0.0, 1.0]`

### 2. Feature Extraction — HOG + Raw Pixels
- **Raw pixels:** 128×128 = 16,384 features
- **HOG (Histogram of Oriented Gradients):** 8,100 features
  - Captures edges and shapes (cat ears, dog snout, etc.)
  - Much more informative than raw pixels for SVM
- **Combined:** 24,484 features total

### 3. Feature Scaling
- `StandardScaler` applied to normalize all features to zero mean and unit variance

### 4. Dimensionality Reduction — PCA
- Reduced from **24,484 → 350 principal components**
- Retains **75.9%** of variance
- Makes SVM training feasible and faster

### 5. SVM Training
- Kernel: **RBF (Radial Basis Function)**
- C: **1** (regularization)
- gamma: **scale** (auto-computed)

---

## 📈 Output Plots

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### PCA Explained Variance
![PCA Variance](pca_variance.png)

### Sample Predictions
![Sample Predictions](sample_predictions.png)

---

## 🚀 How to Run

### Step 1 — Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/prodigy_ml_03.git
cd prodigy_ml_03
```

### Step 2 — Install dependencies
```bash
pip install numpy opencv-python scikit-learn matplotlib seaborn tqdm scikit-image
```

### Step 3 — Download dataset
Download from [Kaggle](https://www.kaggle.com/c/dogs-vs-cats/data) and place images in:
```
data/petImages/Cat/
data/petImages/Dog/
```

### Step 4 — Run the classifier
```bash
python svm_classifier.py
```

---

## 🧠 Why SVM for Image Classification?

- SVM is a classic and powerful ML algorithm for binary classification
- Works well with high-dimensional data after feature extraction
- RBF kernel creates non-linear decision boundaries
- Interpretable and well-understood mathematically

### Limitations
- SVM does not understand spatial relationships between pixels natively
- Deep learning (CNN) can achieve 98%+ on this task
- Training time grows with dataset size

---

## 🔧 Configuration

You can modify these settings in `svm_classifier.py`:

```python
IMG_SIZE       = 128    # Image resize dimension
MAX_PER_CLASS  = 2000   # Images per class to load
PCA_COMPONENTS = 350    # PCA components
SVM_KERNEL     = "rbf"  # SVM kernel type
SVM_C          = 1      # Regularization parameter
```

---

## 👨‍💻 Author

- **Name:** Your Name
- **Internship:** Prodigy InfoTech
- **Task:** ML Task 03 — Image Classification using SVM

---

## 📄 License

This project is for educational and internship purposes.
