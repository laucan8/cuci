# Cuci 🧺

Dashboard HP untuk mesin cuci LG ThinQ (FV1409D3V) di **https://laucan8.github.io/cuci/**

- **Live**: animasi mesin cuci (drum berputar, air, busa, uap saat mengeringkan, getar saat peras, laci deterjen menetes saat loop isi air), sisa waktu, daya, dan biaya berjalan.
- **Sensor**: lebih dari 40 data, terdiri dari data API LG, sensor turunan (loop isi air, timer belum jalan, tanpa progres, laju program, durasi tiap tahap, energi, air), diagnosa 10 kode error, dan status koneksi.
- **Biaya**: estimasi kWh dan Rupiah per tahap dan per siklus, simulasi program (misalnya Wash+Dry 6:39 vs jemur), rekap bulanan, tarif PLN per golongan, dan model daya yang bisa diatur.
- **Riwayat**: setiap siklus tercatat (selesai, dihentikan, atau mulai ulang) lengkap dengan anomali dan notifikasi.
- **Kontrol**: Start, Jeda, Wake, Matikan lewat GitHub Actions.

Data dibaca dari branch `data` milik repo backend [`laucan8/lg-washer-monitor`](https://github.com/laucan8/lg-washer-monitor). Repo itu yang membaca API LG tiap ±5 menit dan mengirim notifikasi ntfy.

> Energi dan biaya adalah **estimasi**: durasi tiap tahap × daya rata-rata per tahap (bisa diatur di tab Biaya). Untuk angka meteran resmi LG, token LG perlu izin *Device Energy Consumption Inquiry*.

Bisa dipasang sebagai aplikasi: Safari → Share → Add to Home Screen.
