# BTC VWAP14 Simulator

Simulator paper trading BTCUSDT (simulasi live tetap BTC; BTC/ETH/SOL/BNB/XRP bisa dipantau live chart-nya dan di-backtest) berbasis bias daily VWAP14 dan fresh cross candle 4 jam.

- Buka: https://faidul028-jpg.github.io/btc-vwap-simulator/
- Bukan saldo real dan tidak mengirim order. Data publik Binance. API key Gemini opsional hanya untuk fitur Pendapat AI (lihat di bawah).
- Versi GitHub Pages hanya berjalan saat halaman terbuka; saldo tersimpan di browser perangkat dan terpisah dari versi PC. Saat dibuka kembali, candle 4 jam yang terlewat diproses berurutan.
- Bisa di-install sebagai aplikasi (PWA) lewat tombol **Install App** atau menu browser.
- Dashboard mobile-first dengan tab Ringkasan (termasuk tombol **Cari Trade Sekarang**: analisa live BTC/ETH/SOL/BNB/XRP, ranking peluang, saran LONG/SHORT hanya bila semua syarat strategi terpenuhi atau TUNGGU dengan pemicu, rencana zona entry/SL/TP1/TP2, alasan dan peringatan risiko; hanya saran analisa, tanpa order otomatis), Chart (panel pantau 5 koin: harga live, perubahan 24 jam, bias daily, jarak ke VWAP14, skor sinyal 4 jam, status sinyal; klik kartu untuk chart candlestick+VWAP14 live koin itu, timeframe 1 menit–1 bulan), Jurnal & Statistik (equity curve, PnL per bulan, long vs short, streak), Backtest multi-koin BTC/ETH/SOL/BNB/XRP (sekitar 166 hari / 1 / 3 / 5 tahun, rincian per tahun, dan mode Bandingkan semua koin), dan Pengaturan & Data.
- Backup JSON dapat di-export/import dan kompatibel dengan versi PC. Export trade CSV juga tersedia.
- Notifikasi browser hanya muncul saat halaman terbuka. Notifikasi WhatsApp diatur terpisah oleh Muse; tool ini tidak mengirim WhatsApp sendiri.

**Pendapat AI (Gemini, opsional):** setelah Cari Trade Sekarang, tombol **Minta pendapat AI** mengirim hanya ringkasan hasil scan 5 koin ke Gemini untuk dijelaskan (ringkasan pasar, paling layak dipantau, yang dihindari, rencana tindakan, risiko utama). AI adalah penasihat: dilarang mengubah angka/saran tool dan dilarang menyuruh entry bila tool bilang TUNGGU. Cara pakai: buat API key gratis di [Google AI Studio](https://aistudio.google.com/apikey), tempel di tab Pengaturan & Data → Analisa AI Gemini, tekan Simpan. Key hanya tersimpan di localStorage browser perangkat itu — tidak dikirim ke server PC/GitHub, tidak masuk backup/export JSON, dan tidak tampil lagi setelah disimpan; browser memanggil Gemini langsung (header `x-goog-api-key`). Model bawaan hemat `gemini-3.5-flash-lite`, bisa diganti di pengaturan. Tanpa key, semua fitur lain tetap bekerja. Jangan bagikan API key ke siapa pun.

SL pada Cari Trade Sekarang dihitung dari level invalidasi antara entry acuan dan VWAP 4 jam, ditambah buffer 0,5×ATR14 4 jam; TP1=1,5R dan TP2=2,5R sebagai rencana/batas risiko, sedangkan exit utama strategi tetap cross candle 4 jam.

Strategi entry/exit tidak berubah: bias daily VWAP14, batas jarak daily, fresh confirmed 4h close-cross, skor kualitas 4 poin, exit opposite cross atau bias daily berbalik, fee simulasi 0,07% per eksekusi.
