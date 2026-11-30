# Klorofil-a Segara Anakan, Cilacap (Sentinel-2, 2023 sampai 2025)

UAS Sistem Informasi Geografi, Opsi B (Ecological Layer), Universitas Muhammadiyah Purwokerto.

Proyek ini memperkirakan klorofil-a (Chl-a) di perairan Segara Anakan dari citra Sentinel-2 di Google Earth Engine (GEE), membandingkan musim hujan dengan musim kemarau, menguji hubungannya dengan curah hujan CHIRPS, dan menyusun zona prioritas pemantauan.

Tim: Aldhi Syahrul Syabani, Relita Anindya, Maulida Fakhriza, Alwi A.

## Isi repositori

| File | Keterangan |
|---|---|
| `UAS_SIG_Chla_SegaraAnakan.ipynb` | Notebook utama (GEE dan Python), lengkap dengan output |
| `chla_musim_hujan.tif`, `chla_musim_kemarau.tif` | Raster Chl-a komposit median per musim (30 m, EPSG:4326) |
| `statistik_musiman.csv` | Statistik zonal per musim dan zona |
| `chla_bulanan_laguna_2023_2025.csv` | Rerata Chl-a bulanan zona laguna dan jumlah scene |
| `chla_hujan_bulanan.csv` | Chl-a bulanan dan curah hujan CHIRPS |
| `zona_potensi_chla_statistik.csv` | Luas tiap kelas zonasi relatif |
| `peta_chla_musiman_v2.png` | Peta Chl-a musim hujan dan kemarau |
| `grafik_chla_bulanan_v2.png` | Grafik Chl-a bulanan |
| `grafik_hujan_chla.png` | Curah hujan dan Chl-a bulanan |
| `peta_zonasi_chla.png` | Peta zonasi relatif |

## Metode singkat

- Data: `COPERNICUS/S2_SR_HARMONIZED` (Sentinel-2) dan `UCSB-CHG/CHIRPS/DAILY`, 2023 sampai 2025.
- Awan disaring dengan band SCL, air dipisahkan dengan NDWI di atas 0,1, piksel dengan kurang dari 3 observasi valid dibuang.
- Chl-a dihitung dari NDCI dengan persamaan Mishra & Mishra (2012).
- Musim hujan: Desember sampai Maret. Musim kemarau: Juni sampai September.
- Hubungan dengan hujan: korelasi peringkat Spearman pada 12 bulan klimatologi.
- Zonasi: filter penghalus 5 piksel, gumpalan air kecil dibuang, kelas tinggi memakai persentil ke-67 per musim, dua musim digabung menjadi empat kelas.

## Cara menjalankan

1. Buka notebook di Google Colab.
2. Isi `PROJECT_ID` pada sel parameter dengan proyek Google Cloud yang sudah terdaftar untuk Earth Engine.
3. Jalankan semua sel dari atas dan masuk saat diminta autentikasi.
4. Sel zonasi membaca GeoTIFF yang dibuat sel peta musiman, jadi urutannya jangan dibalik.

## Keterbatasan

- Persamaan Chl-a belum dikalibrasi dengan data lapangan, jadi nilainya dibaca sebagai indeks relatif.
- Sedimen dari sungai dapat ikut memengaruhi sinyal pada musim hujan.
- Batas zona laguna ditentukan secara visual, dan sebagian perairan dangkal laguna tidak terwakili karena masker air.
- Zonasi adalah zona prioritas pemantauan, bukan peta kesesuaian habitat atau lokasi budidaya yang sudah divalidasi.
