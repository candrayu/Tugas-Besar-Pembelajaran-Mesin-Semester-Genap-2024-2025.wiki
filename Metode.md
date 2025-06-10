# Metode Clustering untuk Analisis Customer Churn

## Metode yang Direkomendasikan

### 1. **K-Means** (Implementasi dari Scratch)
- **Alasan Penggunaan**: 
  - Optimal untuk dataset berukuran sedang (7.043 baris)
  - Efisien secara komputasi
  - Interpretasi hasil yang intuitif
- **Karakteristik**:
  - Membagi data ke dalam K cluster spherical
  - Minimasi within-cluster variance
- **Parameter Kunci**:
  - `n_clusters`: Tentukan dengan Elbow Method
  - `max_iter`: Batas iterasi (default 300)
  - `init`: Inisialisasi centroid ('random' atau 'k-means++')

### 2. **Hierarchical Clustering (Agglomerative)**
- **Alasan Penggunaan**:
  - Menunjukkan hubungan hierarkis antar pelanggan
  - Tidak memerlukan spesifikasi jumlah cluster awal
  - Visualisasi dendrogram yang informatif
- **Pendekatan**:
  - Bottom-up (setiap titik mulai sebagai cluster terpisah)
- **Metode Linkage**:
  - `ward`: Minimasi variance dalam cluster (default)
  - `complete`: Berdasarkan jarak maksimum antar cluster
  - `average`: Berdasarkan jarak rata-rata

## Perbandingan Metode

| Aspek            | K-Means                          | Hierarchical Clustering         |
|------------------|----------------------------------|---------------------------------|
| **Kecepatan**    | Cepat (O(n))                    | Lambat (O(n³))                 |
| **Output**       | Partisi flat                    | Struktur hierarkis             |
| **Deterministik**| Tidak (tergantung inisialisasi) | Ya                             |
| **Use Case**     | Segmentasi pelanggan            | Analisis hubungan antar grup   |

## **Implementasi K-Means**

```python
# Implementasi dari scratch
import numpy as np

def k_means(X, n_clusters=3, max_iters=100):
    # 1. Inisialisasi centroid secara acak
    centroids = X[np.random.choice(X.shape[0], n_clusters, replace=False)]
    
    for _ in range(max_iters):
        # 2. Hitung jarak ke centroid
        distances = np.linalg.norm(X[:, np.newaxis] - centroids, axis=2)
        
        # 3. Assign cluster
        labels = np.argmin(distances, axis=1)
        
        # 4. Update centroid
        new_centroids = np.array([X[labels == i].mean(axis=0) 
                                for i in range(n_clusters)])
        
        # 5. Cek konvergensi
        if np.all(centroids == new_centroids):
            break
        centroids = new_centroids
    
    return labels, centroids
```

### 2. Hierarchical Clustering (Agglomerative)

**Alasan Pemilihan:**
- Menampilkan hubungan antar data secara **hierarkis**
- Cocok untuk **eksplorasi awal** segmentasi pelanggan
- Tidak membutuhkan jumlah cluster di awal

**Metode Linkage yang Umum Digunakan:**
- `ward`: Menggabungkan dua cluster yang menghasilkan peningkatan variansi terkecil (**default dan disarankan**)
- `average`: Menggunakan rata-rata jarak antar anggota cluster
- `complete`: Menggunakan jarak maksimum antar anggota

---

### Implementasi Agglomerative Clustering (From Scratch)

```python
import numpy as np

def euclidean_distance(a, b):
    return np.linalg.norm(a - b)

def hierarchical_clustering(X, n_clusters=3):
    # Mulai dari setiap titik sebagai cluster terpisah
    clusters = [[i] for i in range(len(X))]

    # Matriks jarak awal
    distances = {
        (i, j): euclidean_distance(X[i], X[j])
        for i in range(len(X)) for j in range(i+1, len(X))
    }

    while len(clusters) > n_clusters:
        # Cari dua cluster terdekat
        closest_pair = min(distances, key=distances.get)
        i, j = closest_pair

        # Gabungkan cluster j ke i
        new_cluster = clusters[i] + clusters[j]
        clusters[i] = new_cluster
        clusters[j] = []

        # Update jarak (gunakan average linkage)
        for k in range(len(clusters)):
            if k != i and clusters[k]:
                dist = np.mean([
                    euclidean_distance(X[p1], X[p2])
                    for p1 in clusters[i] for p2 in clusters[k]
                ])
                distances[(min(i, k), max(i, k))] = dist

        # Hapus cluster j dan jarak terkait
        clusters = [c for c in clusters if c]
        distances = {
            (i, j): d for (i, j), d in distances.items()
            if i != j and i < len(clusters) and j < len(clusters)
        }

    # Buat label untuk setiap data
    labels = np.zeros(len(X), dtype=int)
    for cluster_idx, cluster in enumerate(clusters):
        for index in cluster:
            labels[index] = cluster_idx

    return labels
```