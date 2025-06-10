# Dataset Telco Customer Churn

## Metadata
Dataset ini berisi informasi pelanggan perusahaan telekomunikasi dengan label churn (berhenti berlangganan). Terdapat **21 fitur** yang mencakup:

### **Fitur Kunci**:
- **Demografi**: 
  - `gender` (Jenis kelamin)
  - `SeniorCitizen` (Apakah pelanggan lansia? 0=Tidak, 1=Ya)
  - `Partner/Dependents` (Status hubungan)

- **Layanan**: 
  - `PhoneService`, `MultipleLines`, `InternetService`, `StreamingTV`, dll.
  
- **Keuangan**: 
  - `MonthlyCharges` (Biaya bulanan)
  - `TotalCharges` (Total biaya selama berlangganan)
  
- **Target**: 
  - `Churn` (Apakah pelanggan berhenti? `Yes`/`No`)

### **Sumber Data**:
- [Kaggle: Telco Customer Churn](https://www.kaggle.com/datasets/palashfendarkar/wa-fnusec-telcocustomerchurn)
- Jumlah baris: 7,043
- Jenis data: Campuran (numerik & kategorikal)

---

## Contoh Data (4 Baris Pertama)

| customerID   | gender | SeniorCitizen | Partner | Dependents | tenure | PhoneService | MultipleLines      | InternetService | OnlineSecurity | ... | Contract         | PaperlessBilling | PaymentMethod           | MonthlyCharges | TotalCharges | Churn |
|--------------|--------|---------------|---------|------------|--------|--------------|--------------------|-----------------|----------------|-----|------------------|------------------|-------------------------|----------------|--------------|-------|
| 7590-VHVEG  | Female | 0             | Yes     | No         | 1      | No           | No phone service   | DSL             | No             | ... | Month-to-month   | Yes              | Electronic check        | 29.85          | 29.85        | No    |
| 5575-GNVDE  | Male   | 0             | No      | No         | 34     | Yes          | No                 | DSL             | Yes            | ... | One year         | No               | Mailed check            | 56.95          | 1889.5       | No    |
| 3668-QPYBK  | Male   | 0             | No      | No         | 2      | Yes          | No                 | DSL             | Yes            | ... | Month-to-month   | Yes              | Mailed check            | 53.85          | 108.15       | Yes   |
| 7795-CFOCW  | Male   | 0             | No      | No         | 45     | No           | No phone service   | DSL             | Yes            | ... | One year         | No               | Bank transfer (automatic)| 42.30          | 1840.75      | No    |

*Kolom yang tidak ditampilkan: `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`*

---

## **Catatan Praproses**
1. **Missing Values**: 
   - Kolom `TotalCharges` memiliki 11 nilai kosong (akan diisi median).
2. **Encoding**:
   - Fitur kategorikal seperti `gender` dan `Churn` perlu di-encode (e.g., Label Encoding).
3. **Scaling**:
   - Fitur numerik (`tenure`, `MonthlyCharges`) perlu dinormalisasi.

