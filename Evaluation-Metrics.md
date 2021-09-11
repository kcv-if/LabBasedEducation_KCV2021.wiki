# Evaluation Metrics

##### Table of Contents  
- [Introduction](#introduction)  
- [Confusion Matrix](#confusion-matrix)
- [Supervised Metrics](#supervised-metrics)
  - [Accuracy](#accuracy)
  - [Precision](#precision)
  - [Recall](#recall)
  - [F1-Score](#f1-score)
  - [Mean Squared Error](#mean-squared-error)
- [Unsupervised Metrics](#unsupervised-metrics)
  - [Elbow Method](#elbow-method)

- [Reference](#reference)

## Introduction
Evaluation Metrics dalam dunia Machine Learning digunakan untuk mengukur kualitas model statistik dan Machine Learning. Evaluasi pada pengerjaan project machine learning merupakan tahapan yang penting dilakukan karena evaluasi dapat memberikan gambaran secara objektif bagaimana performa dari model yang sedang dibuat. 

Metrics dalam evaluasi model machine learning sangat beragam, untuk itu sangat penting bagi kita untuk mengetahui kegunaan masing-masing metrics agar evaluasi yang dihasilkan merepresentasikan hasil yang sesuai dengan variabel project yang sedang dikerjakan.

## Confusion Matrix
Confusion Matrix adalah sebuah tabel yang memvisualisasikan performa dari sebuah algoritma Machine Learning.

![image](https://user-images.githubusercontent.com/55347970/132946106-625931b1-0087-4323-985f-cff91406062b.png)

Kita dapat membaca confusion matrix dengan memahami empat terminologi dibawah
- **True Positive** : Jumlah prediksi dimana model benar memprediksi kelas positif sebagai positif
- **True Negative** : Jumlah prediksi dimana model benar memprediksi kelas negatif sebagai negatif
- **False Positive** : Jumlah prediksi dimana model salah memprediksi kelas negatif sebagai positif
- **False Negative** : Jumlah prediksi dimana model salah memprediksi kelas positif sebagai negatif

```
sklearn.metrics.confusion_matrix(y_true, y_pred))
```

## Supervised Metrics
### Accuracy
Accuracy adalah metrics paling mudah dimengerti. Accuracy didefinisikan sebagai total prediksi benar dibanding semua kasus uji
`Accuracy = (TP + TN) / (TP + FP + FN + TN)`.

Accuracy adalah metrics yang bagus digunakan pada permasalahan dengan data yang balance

> **Caveats**<br>
> Let us say that our target class is very sparse. Do we want accuracy as a metric of our model performance? What if we are predicting if an asteroid will hit the earth? Just say No all the time. And you will be 99% accurate. My model can be reasonably accurate, but not at all valuable.

```
sklearn.metrics.accuracy_score(y_true, y_pred)
```

### Precision
Precision dapat diartikan sebagai proporsi prediksi kelas positif sebagai True Positive `Precision = (TP)/(TP+FP)`

Precision dapat digunakan ketika kita ingin sangat yakin dengan prediksi model yang kita buat.

> **Caveats**<br>
> Being very precise means our model will leave a lot of credit defaulters untouched and hence lose money.

```
sklearn.metrics.precision_score(y_true, y_pred)
```

### Recall
Recall dapat diartikan sebagai proporsi True Positive yang diklasifikasikan dengan benar `Recall = (TP)/(TP+FN)`.

Recall adalah metrics yang bagus digunakan ketika kita ingin menangkap Positif sebanyak-banyaknya

> **Caveats**<br>
> Recall is 1 if we predict 1 for all examples

```
sklearn.metrics.recall_score(y_true, y_pred)
```

### F1 Score
F1 score adalah nilai harmonic mean dari precision dan recall

![image](https://user-images.githubusercontent.com/55347970/132947029-65eabc6c-b206-4fc4-a51b-14e166aa3275.png)

F1 score digunakan ketika kita ingin menyeimbangkan precision dan recall pada model classifier kita. F1 score bagus digunakan ketika data yang dimiliki imbalance

> **Caveats**<br>
> If you are a police inspector and you want to catch criminals, you want to be sure that the person you catch is a criminal (Precision) and you also want to capture as many criminals (Recall) as possible. The F1 score manages this tradeoff.

```
sklearn.metrics.f1_score(y_true, y_pred)
```

### Mean Squared Error
Mean Squared Error atau MSE adalah metrics yang digunakan pada regression. MSE adalah jarak euclidean dari nilai yang diestimasi dengan nilai sebenarnya.
![image](https://user-images.githubusercontent.com/55347970/132947232-786063b6-311f-40c7-8311-bc1b7fa1109b.png)

```
sklearn.metrics.mean_squared_error(y_true, y_pred)
```

## Unsupervised Metrics
### Elbow Method
Elbow Method adalah salah satu metode yang digunakan untuk mengevaluasi jumlah kluster optimal  yang terbentuk pada K-Means Clustering. Nilai yang dievaluasi adalah jarak euclidean dari cluster yang terbentuk.

![image](https://user-images.githubusercontent.com/55347970/132947574-ec0b939f-caed-4199-9d11-e8ca358403bb.png)

Cara melakukan evaluasi adalah dengan mengamati grafik dan temukan nilai k yang jaraknya tajam dan curam. 

```
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt
import matplotlib.style as style

range_n_clusters = [1, 2, 3, 4, 5, 6]
avg_distance=[]
for n_clusters in range_n_clusters:
  clusterer = KMeans(n_clusters=n_clusters, random_state=42).fit(X)
  avg_distance.append(clusterer.inertia_)

style.use("fivethirtyeight")
plt.plot(range_n_clusters, avg_distance)
plt.xlabel("Number of Clusters (k)")
plt.ylabel("Distance")
plt.show()
```

## Reference
- [What are Evaluation Metrics?](https://deepai.org/machine-learning-glossary-and-terms/evaluation-metrics)
- [Confusion Matrix](https://en.wikipedia.org/wiki/Confusion_matrix)
- [Confusion Matrix for Your Multi-Class Machine Learning Model](https://towardsdatascience.com/confusion-matrix-for-your-multi-class-machine-learning-model-ff9aa3bf7826)
- [How To Evaluate Unsupervised Learning Models](https://towardsdatascience.com/how-to-evaluate-unsupervised-learning-models-3aa85bd98aa2)
- [The 5 Classification Evaluation metrics every Data Scientist must know](https://towardsdatascience.com/the-5-classification-evaluation-metrics-you-must-know-aa97784ff226)
- [scikit-learn Metrics and scoring: quantifying the quality of predictions](https://scikit-learn.org/stable/modules/model_evaluation.html#model-evaluation)