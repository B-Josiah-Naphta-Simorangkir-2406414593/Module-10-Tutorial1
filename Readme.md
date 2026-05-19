## Experiment 1.2: Understanding how it works

### Analisis Output Terminal
![Screen Capture](image/Screenshot 2026-05-19 at 19.43.12.png)
Berdasarkan hasil eksekusi program, teks `"hey hey"` dicetak terlebih dahulu sebelum `"howdy!"` dan `"done!"`, meskipun secara urutan baris kode perintah `println!("... hey hey")` ditulis setelah blok `spawner.spawn(...)`.

### Mengapa Hasilnya Demikian?
1. **Sifat Non-Blocking dari `spawner.spawn`**: 
   Fungsi `spawner.spawn` tidak langsung mengeksekusi kode di dalam blok `async {}`. Fungsi ini hanya bertugas membungkus blok asinkron tersebut menjadi sebuah *Task* (tugas) lalu memasukkannya ke dalam antrian (*ready queue*) milik *Executor*. Setelah tugas dimasukkan ke antrian, *main thread* langsung melanjutkan eksekusi ke baris berikutnya tanpa menunggu tugas tersebut selesai ataupun dimulai.

2. **Analogi Antrian Kasir**:
   Bayangkan lo sedang memesan makanan di kasir sebuah restoran. Proses `spawner.spawn` itu seperti kasir mencatat pesanan lo dan mengirimkan kertas pesanan tersebut ke dapur (antrian). Setelah kertas dikirim, kasir tidak berdiri diam menunggu makanan lo matang. Kasir langsung melayani aktivitas lain di depannya, yaitu mencetak struk belanja atau menyapa pelanggan lain (`println!("... hey hey")`).

3. **Peran `executor.run()`**:
   Blok kode di dalam `async` (seperti mencetak `"howdy!"` dan menunggu `TimerFuture` selama 2 detik) baru benar-benar diproses dan dijalankan ketika program menyentuh baris `executor.run()`. Di sinilah *Executor* mulai aktif bekerja mengambil tugas-tugas yang tadi sudah dititipkan di dalam antrian. Oleh karena itu, baris kode sinkron yang berada di luar blok asinkron akan selalu selesai dieksekusi lebih dulu oleh thread utama.