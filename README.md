# SmartCart 🛒

SmartCart is an **unsupervised machine learning project** that categorizes customers of a shopping website into **four distinct groups**.
This helps businesses better understand customer behavior and enables more targeted marketing strategies.

The project applies clustering algorithms to identify patterns in customer data and visualize the different types of customers.

---

## 📌 Project Objective

The goal of this project is to:

* Analyze customer data from a shopping platform
* Group customers into meaningful segments
* Visualize customer clusters
* Demonstrate practical use of **unsupervised learning**

Customer segmentation can help companies:

* Understand different customer types
* Personalize marketing strategies
* Improve product recommendations

---

## ⚙️ Algorithms Used

This project uses two clustering techniques:

* **K-Means Clustering**
* **Agglomerative Clustering (Hierarchical Clustering)**

To determine the optimal number of clusters, the **Elbow Method** is used with the help of the `kneed` library.

---

## 📂 Dataset

Dataset used:

```
smartcart_customers.csv
```

The dataset is included in this repository and contains customer data used for clustering.

---

## 🛠️ Libraries Used

The following Python libraries are used:

* pandas
* numpy
* matplotlib
* scikit-learn
* kneed

---

## 📊 Output

The notebook generates **visualizations showing different customer clusters**.
These visualizations help in understanding how customers are grouped based on their behavior.

Example insights may include:

* High-value customers
* Frequent buyers
* Occasional shoppers
* Low-engagement customers

---

## ▶️ How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/smartcart.git
```

2. Navigate to the project folder

```bash
cd smartcart
```

3. Make sure the dataset file `smartcart_customers.csv` is in the same directory as the notebook.

4. Open the notebook file in Jupyter Notebook or Jupyter Lab.

5. Run all cells to reproduce the clustering results and visualizations.

---

## 📓 Project File

The main implementation is provided in a **Jupyter Notebook (.ipynb)** file which performs:

* Data loading
* Data preprocessing
* Cluster analysis
* Visualization

---

## 🎯 Learning Goal

This project was created to explore and understand **unsupervised learning techniques**, especially clustering algorithms, and how they can be applied to real-world datasets.

---

## 🚀 Future Improvements

Possible improvements for this project:

* Add more features to improve clustering accuracy
* Try additional clustering algorithms like DBSCAN
* Build a simple dashboard for visualization
* Deploy as a web app for interactive exploration

---

## 👨‍💻 Author

Aditya Bhagat

---

⭐ If you found this project useful, feel free to **star the repository**.
