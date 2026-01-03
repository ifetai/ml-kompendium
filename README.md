# 🤖 Machine Learning Kompendium - Jupyter Notebooks

Praktische Jupyter Notebooks zum Erlernen von Machine Learning. Jedes Notebook enthält ausführliche Erklärungen, interaktive Beispiele und Übungen mit Lösungen.

## 📚 Inhalt

| # | Kapitel | Themen |
|---|---------|--------|
| 01 | **Die große Idee** | ML-Paradigma, Supervised vs. Unsupervised, Regression vs. Klassifikation, Generalisierung |
| 02 | **Daten verstehen** | EDA, Pandas, Visualisierung, Datentypen, Missing Values, Feature Engineering |
| 03 | **Das ML-Experiment** | Train/Test Split, Cross-Validation, Data Leakage, Pipelines |
| 04 | **Modelle bewerten** | MSE, RMSE, MAE, R², Accuracy, Precision, Recall, F1, ROC-AUC, Confusion Matrix |
| 05 | **Lineare Regression** | Einfache & Multiple Regression, Polynomiale Regression, Ridge, Lasso |
| 06 | **Logistische Regression** | Sigmoid, Binäre Klassifikation, Entscheidungsgrenze, Mehrklassen |
| 07 | **Neuronale Netze** | Perceptron, Aktivierungsfunktionen, XOR-Problem, MLP |
| 08 | **Gradient Descent** | Optimierung, Learning Rate, Batch vs. SGD vs. Mini-Batch |
| 09 | **PyTorch** | Tensoren, Autograd, nn.Module, Training Loop |
| 10 | **Support Vector Machines** | Maximum Margin, Support Vectors, Kernel-Trick, C und gamma |
| 11 | **Decision Trees** | Entscheidungsbäume, Overfitting, Random Forests, Feature Importance |
| 12 | **Ensemble-Methoden** | Bagging, Boosting, AdaBoost, Gradient Boosting, Voting, Stacking |
| 13 | **Dimensionalitätsreduktion** | PCA, Erklärte Varianz, Scree Plot, t-SNE |
| 14 | **Clustering** | K-Means, Elbow-Methode, DBSCAN, Hierarchisches Clustering |
| 15 | **Ausblick** | Zusammenfassung, Algorithmen-Vergleich, Workflow-Checkliste, Ressourcen |

## 🎯 Für wen sind diese Notebooks?

- **Einsteiger** die ML von Grund auf lernen wollen
- **Studierende** die ein begleitendes Praktikum suchen
- **Praktiker** die ihr Wissen auffrischen möchten

## ✨ Features

- 📖 **Ausführliche Erklärungen** vor jedem Code-Block
- 📊 **Visualisierungen** mit Interpretationshilfen
- 🎯 **Übungen** mit vollständigen Lösungen
- 📝 **Zusammenfassungen** am Ende jedes Kapitels
- 🔗 **Aufeinander aufbauend** - vom Einfachen zum Komplexen

## 🛠️ Installation

### Voraussetzungen

- Python 3.8+
- Jupyter Notebook oder JupyterLab

### Setup

```bash
# Repository klonen
git clone https://github.com/ifetai/ml-kompendium.git
cd ml-kompendium

# (Optional) Virtuelle Umgebung erstellen
python -m venv venv
source venv/bin/activate  # Linux/Mac
# oder: venv\Scripts\activate  # Windows

# Abhängigkeiten installieren
pip install -r requirements.txt

# Jupyter starten
jupyter notebook
```

### Benötigte Pakete

```
numpy
pandas
matplotlib
seaborn
scikit-learn
torch  # für Kapitel 9
scipy
```

Oder mit einer einzigen Zeile:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn torch scipy
```

## 📂 Struktur

```
ml-kompendium/
├── README.md
├── requirements.txt
├── Kapitel_01_Die_grosse_Idee.ipynb
├── Kapitel_02_Daten_verstehen.ipynb
├── Kapitel_03_Das_ML_Experiment.ipynb
├── Kapitel_04_Modelle_bewerten.ipynb
├── Kapitel_05_Regression.ipynb
├── Kapitel_06_Logistische_Regression.ipynb
├── Kapitel_07_Neuronale_Netze.ipynb
├── Kapitel_08_Gradient_Descent.ipynb
├── Kapitel_09_PyTorch.ipynb
├── Kapitel_10_SVM.ipynb
├── Kapitel_11_Decision_Trees.ipynb
├── Kapitel_12_Ensemble.ipynb
├── Kapitel_13_Dimensionalitaetsreduktion.ipynb
├── Kapitel_14_Clustering.ipynb
└── Kapitel_15_Ausblick.ipynb
```

## 🚀 Schnellstart

1. Starte mit **Kapitel 01** für die Grundlagen
2. Arbeite die Kapitel der Reihe nach durch
3. Führe jeden Code-Block aus und experimentiere
4. Löse die Übungen selbst, bevor du die Lösungen anschaust

## 📖 Begleitendes Material

Diese Notebooks sind Teil des **Machine Learning Kompendiums**. Die vollständige interaktive Version mit Visualisierungen findest du unter:

🔗 [[Link zum Online-Buch einfügen]](https://books.young-hackers.com/reader.php?book=ml&k=1)

## 🤝 Beitragen

Feedback und Verbesserungsvorschläge sind willkommen! Erstelle gerne ein Issue oder einen Pull Request.

## 📄 Lizenz

MIT License - siehe [LICENSE](LICENSE) für Details.

---

**Viel Erfolg beim Lernen!** 🎓
