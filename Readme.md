## Experiment 1.2: Understanding how it works

### Analisis Output Terminal
![Screen Capture](image/Screenshot%202026-05-19%20at%2019.43.12.png)
Berdasarkan hasil eksekusi program, teks `"hey hey"` dicetak terlebih dahulu sebelum `"howdy!"` dan `"done!"`, meskipun secara urutan baris kode perintah `println!("... hey hey")` ditulis setelah blok `spawner.spawn(...)`.

### Mengapa Hasilnya Demikian?
1. **Sifat Non-Blocking dari `spawner.spawn`**: 
   Fungsi `spawner.spawn` tidak langsung mengeksekusi kode di dalam blok `async {}`. Fungsi ini hanya bertugas membungkus blok asinkron tersebut menjadi sebuah *Task* (tugas) lalu memasukkannya ke dalam antrian (*ready queue*) milik *Executor*. Setelah tugas dimasukkan ke antrian, *main thread* langsung melanjutkan eksekusi ke baris berikutnya tanpa menunggu tugas tersebut selesai ataupun dimulai.

2. **Analogi Antrian Kasir**:
   Bayangkan lo sedang memesan makanan di kasir sebuah restoran. Proses `spawner.spawn` itu seperti kasir mencatat pesanan lo dan mengirimkan kertas pesanan tersebut ke dapur (antrian). Setelah kertas dikirim, kasir tidak berdiri diam menunggu makanan lo matang. Kasir langsung melayani aktivitas lain di depannya, yaitu mencetak struk belanja atau menyapa pelanggan lain (`println!("... hey hey")`).

3. **Peran `executor.run()`**:
   Blok kode di dalam `async` (seperti mencetak `"howdy!"` dan menunggu `TimerFuture` selama 2 detik) baru benar-benar diproses dan dijalankan ketika program menyentuh baris `executor.run()`. Di sinilah *Executor* mulai aktif bekerja mengambil tugas-tugas yang tadi sudah dititipkan di dalam antrian. Oleh karena itu, baris kode sinkron yang berada di luar blok asinkron akan selalu selesai dieksekusi lebih dulu oleh thread utama.

   ## Experiment 1.3: Multiple Spawn and removing drop

### Skenario 1: Multiple Spawn
![Screen Capture](image/Screenshot%202026-05-19%20at%2019.52.01.png)
**Apa efek dari spawning berkali-kali?**
Ketika kita melakukan *spawn* tiga tugas berbeda, *executor* akan menjalankan ketiganya secara asinkron (berbarengan). Alih-alih menunggu tugas 1 selesai total (tunggu 2 detik) baru lanjut tugas 2, *executor* akan memulai tugas 1, lalu saat tugas 1 sedang "menunggu" (*sleeping* selama 2 detik dan mengembalikan `Poll::Pending`), *executor* langsung berpindah mengeksekusi tugas 2, dan seterusnya. Hasilnya, ketiga teks "howdy" tercetak secara langsung, dan setelah jeda 2 detik berlalu untuk ketiganya, teks "done" juga tercetak hampir bersamaan.

### Skenario 2: Removing `drop(spawner)`
![Screen Capture](image/Screenshot%202026-05-19%20at%2019.52.55.png)
**Apa fungsi spawner, executor, dan drop? Bagaimana korelasinya?**
* **Spawner:** Bertugas sebagai pengirim (*sender*). Analogi sederhananya, *Spawner* ini seperti kasir yang menerima pesanan pelanggan dan memasukkannya ke dalam sistem antrian pesanan.
* **Executor:** Bertugas sebagai penerima (*receiver*) dan pengeksekusi. Ini seperti koki di dapur yang mengambil pesanan dari sistem antrian lalu memasaknya.
* **Drop:** Bertugas memutus koneksi/menutup saluran antara pengirim dan penerima. Ini menandakan bahwa restoran sudah tutup dan tidak ada pesanan lagi dari kasir.

**Kenapa program tidak mau berhenti (hang) ketika `drop(spawner)` dihapus?**
Perintah `executor.run()` didesain untuk terus mengambil tugas selama saluran (*channel*) dari *Spawner* masih terbuka. Jika kita menghapus baris `drop(spawner)`, sistem antrian tidak pernah ditutup. Walaupun semua tugas (3 pesanan tadi) sudah selesai dikerjakan, *Executor* (sang koki) akan tetap diam *standby* menunggu tugas baru masuk dari *Spawner* (sang kasir) yang tidak akan pernah datang lagi. Karena *Executor* tidak pernah menerima sinyal bahwa pengiriman tugas sudah selesai, fungsi `executor.run()` tidak akan pernah mengembalikan nilai (return), sehingga program terus berjalan alias *hang*.