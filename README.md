# Credit Card Customers Data Visualization (Homework 5)
Projek ini berfokus pada Exploratory Data Analysis (EDA) sederhana menggunakan Python untuk memahami profil nasabah kartu kredit dan pola *churn* (nasabah yang berhenti berlangganan) dan termasuk tugas individu dari digitalskola

## Dataset
* **Sumber:** [Kaggle - Credit Card Customers](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers)
* **Deskripsi:** Data berisi informasi demografis (umur, gender, pendidikan, gaji) dan perilaku transaksi nasabah.

## Objectives & Requirements
Sesuai instruksi tugas, notebook ini memuat visualisasi berikut:

### 1. Univariate Analysis 
Visualisasi distribusi data untuk variabel berikut:
* **Attrition Flag:** Pie Chart (Proporsi Churn vs Existing).
* **Gender:** Donut Chart.
* **Education Level:** Horizontal Bar Chart.
* **Income Category:** Vertical Bar Chart.
* **Customer Age:** Histogram (Distribusi Umur).

### Multivariate Analysis (Hubungan Antar Kolom)
* **Countplot:** Hubungan antara tingkat pendidikan dengan status churn.
* **Scatterplot:** Korelasi antara *Total Transaction Count* vs *Total Transaction Amount*.
* **Heatmap:** Matriks korelasi antar variabel numerikal untuk melihat pola hubungan linear.

## Tools & Libraries
* **Language:** Python
* **Libraries:**
    * `pandas` (Data manipulation) [
    * `matplotlib` & `seaborn` 
    * `kagglehub` (Dataset downloading)
## Key Insights (Summary)
1.  **Profil Churn:** Rasio nasabah yang *churn* sekitar 16%. Pola churn tersebar cukup merata di berbagai jenjang pendidikan, sehingga pendidikan bukan faktor utama penentu churn.
2.  **Perilaku Transaksi:** Terdapat korelasi positif yang kuat antara frekuensi transaksi dan nominal transaksi. Nasabah yang *churn* cenderung memiliki frekuensi dan nominal transaksi yang rendah (terlihat mengelompok di area bawah scatterplot).
3.  **Korelasi Fitur:** Variabel seperti `Credit_Limit` memiliki korelasi tinggi dengan `Avg_Open_To_Buy`, namun berkorelasi negatif dengan `Avg_Utilization_Ratio`.

## How to Run
1.  Buka file `HW5_Credit_Card_Visualization.ipynb` di repository ini.
2.  Klik tombol "Open in Colab" jika tersedia, atau download dan upload manual ke Google Colab.
3.  Pastikan `kagglehub` terinstall atau dataset sudah di-upload ke environment.
