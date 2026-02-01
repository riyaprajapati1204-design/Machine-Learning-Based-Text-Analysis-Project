# Machine Learning Based Text Analysis Project

## Overview

This project is a **Machine Learning–based Text Analysis system** that automatically detects the **language of a given text input**. It uses classic **Natural Language Processing (NLP)** techniques along with a **Multinomial Naive Bayes classifier** to perform multi-class language classification.

The model is trained on a dataset containing text samples from multiple languages and predicts the language of any user-provided sentence.

---

## Project Structure

```
├── language.csv        # Dataset used for training and testing
├── translate.ipynb     # Jupyter Notebook with full implementation
├── README.md           # Project documentation
```

---

## Dataset Description

* **File:** `language.csv`
* **Columns:**

  * `Text` – Text samples written in different languages
  * `language` – Corresponding language label

The dataset includes text from multiple languages such as:

* English
* Tamil
* Thai
* Estonian
* Dutch
* Swedish
* and more

This dataset is suitable for supervised multi-class classification.

---

## Technologies Used

* **Python**
* **Pandas & NumPy** – Data handling
* **Scikit-learn** – Machine learning algorithms
* **CountVectorizer** – Text feature extraction
* **Multinomial Naive Bayes** – Classification model
* **Jupyter Notebook** – Development environment

---

## Methodology

1. Load and explore the dataset
2. Check for missing values and data distribution
3. Convert text data into numerical features using **Bag of Words** (CountVectorizer)
4. Split data into training and testing sets
5. Train a **Multinomial Naive Bayes** model
6. Evaluate model accuracy
7. Predict language for user-input text

---

## Model Training

* **Feature Extraction:** Bag of Words
* **Algorithm:** Multinomial Naive Bayes
* **Train-Test Split:** 67% training, 33% testing
* **Random State:** 42

The Naive Bayes classifier is chosen because it performs well on text classification tasks and is computationally efficient.

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Machine-Learning-Based-Text-Analysis.git
cd Machine-Learning-Based-Text-Analysis
```

### 2. Install Dependencies

```bash
pip install numpy pandas scikit-learn
```

### 3. Run the Notebook

Open `translate.ipynb` in Jupyter Notebook and execute all cells.

### 4. Test with Custom Input

At the end of the notebook, enter a sentence when prompted:

```text
Enter a text: Bonjour tout le monde
```

The model will output the predicted language.

---

## Sample Output

```text
['French']
```

---

## Results

The model achieves good accuracy for language detection using simple NLP techniques. Performance may vary depending on text length and language representation in the dataset.

---

## Limitations

* Uses Bag of Words (no semantic understanding)
* Accuracy depends heavily on dataset quality
* Short or mixed-language inputs may reduce accuracy

---

## Future Improvements

* Use **TF-IDF Vectorization**
* Implement **Deep Learning models** (LSTM / Transformers)
* Add **language probability scores**
* Create a **web interface** using Flask or Streamlit

---

## Author

**Riya Rani**
Machine Learning & Data Analysis Enthusiast

---

## License

This project is open-source and available for educational purposes.
