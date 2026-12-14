# Hiyerarşik Kümeleme ile Iris Veri Seti Kümeleme ve Tahmin
Bu projede **Iris** veri setindeki çiçek ölçüleri kullanılarak **Aglomeratif Hiyerarşik Kümeleme** (`AgglomerativeClustering`) uygulanmış ve kullanıcıdan alınan 4 ölçüye göre en yakın kümenin tahmini yapılmıştır.

## 1. Veri Seti ve Ön İşleme
- **Veri Seti:** 150 örnek ve 4 sayısal özellik (`sepal length`, `sepal width`, `petal length`, `petal width`) içeren Iris veri seti.
- **Ön İşleme:** Eksik değer kontrolü yapılmış; kümeleme yalnızca sayısal ölçüler üzerinden yürütülmüştür. Farklı birim/ölçek etkisini gidermek için `StandardScaler` kullanılmıştır.

## 2. Keşifsel Veri Analizi (EDA) ve Görselleştirme
- Özellik dağılımları kutu grafiği (`boxplot`) ile incelenmiştir.
- Küme yapısını ve kesim seviyesini görmek için **Ward bağlantısı** ile dendrogram çizilmiştir.

## 3. Model ve Değerlendirme
- **Algoritma:** `AgglomerativeClustering(n_clusters=3, metric="euclidean", linkage="ward")`.
- **Başarı Metriği:** Küme kalitesi **Silhouette Skoru** ile ölçülmüş ve küme ortalamaları/tür dağılımı ile yorumlanmıştır.
- **Tahmin Mantığı:** Standartlaştırılan yeni ölçü vektörünün 3 küme merkezine olan **Öklid uzaklığı** hesaplanır ve en yakın küme tahmin edilir.

## 4. Kullanım
1. `Kumeleme.ipynb` dosyasını **Google Colab**'da açın.
2. Hücreyi çalıştırın ve ekrana gelen 4 ölçü kutucuğuna değerleri girin.
3. Tahmin kümesini, merkezlere uzaklıkları ve dağılım grafiğini inceleyin.
