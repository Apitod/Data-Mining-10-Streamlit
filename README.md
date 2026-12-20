# Prediksi IPK Akhir Mahasiswa — Streamlit

Aplikasi deployment model regresi linear untuk memprediksi IPK akhir mahasiswa berdasarkan IP Semester 1–3.

## Isi Repository

- `ipk_app.py` — aplikasi Streamlit (input, validasi, error handling, visualisasi)
- `model_ipk_pipeline.pkl` — pipeline `StandardScaler + LinearRegression`
- `model_ipk.pkl` — model `LinearRegression`
- `requirements.txt` — dependensi deployment
- `dataset_alumni_2.csv` — dataset latih
- `Praktik_Tertuntun_Modul10.ipynb` — notebook pelatihan dan serialisasi model

## Menjalankan Lokal

```bash
pip install -r requirements.txt
streamlit run ipk_app.py
```

## Deployment

Streamlit Community Cloud:
- Repository: `Apitod/Data-Mining-10-Streamlit`
- Branch: `main`
- Main file path: `ipk_app.py`

## Author

Razan Muhammad Dhirgham Aswani — NIM 60900124037 — Kelas B
