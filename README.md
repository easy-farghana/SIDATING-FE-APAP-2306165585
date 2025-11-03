# sidating-app-fe

Praktikum Frontend dengan Vue.js untuk memenuhi mata kuliah Arsitektur dan Pemrograman Aplikasi Perusahaan tahun ajaran 2025/2026 semester gasal

## Hasil unit test
![alt text](image.png)

## Jawaban pertanyaan

### Pertanyaan 1
#### Apa yang terjadi setelah git cherry-pick dilakukan?
Setelah menjalankan perintah cherry-pick, file `index.vue` pada branch feat/tutorial-6 yang semulanya kosong, sekarang telah berisi kode yang sesuai dengan isi `index.vue` pada commit pertama dari branch `tutorial6-for-cherrypick` 

#### Apakah kita bisa melakukan cherry-pick tanpa harus melakukan commit?
Tidak. Kita membutuhkan commit-id untuk menjalankan cherry-pick. Apabila kita menjalankan perintah cherrypick tanpa commit-id, maka git akan mengembalikan pesan error (lihat gambar). Maka dari itu, sebuah commit diperlukan untuk melakukan cherry-pick
![ilustrasi](image-1.png)

### Pertanyaan 2
#### Apa yang menjadi penyebab konflik tersebut?
Konflik terjadi karena terdapat dua commit berbeda yang ingin melakukan perubahan di satu file yang sama (`index.vue`). Setelah merge di branch `feat/tutorial-6`, kita menambahkan kode baru pada `index.vue`. Setelah kita melakukan commit pada kode tersebut dan pindah ke branch `tutorial-6-for-merge`, kode yang kita tambahkan pada branch `feat/tutorial-6` akan hilang. Hal ini dikarenakan commit pada branch tutorial-6-for-merge tidak memiliki perubahan terbaru dari branch feat/tutorial-6 sehingga keduanya mengubah bagian file yang sama berdasarkan versi dasar (common ancestor) yang berbeda. Akibatnya, saat dilakukan merge kembali, Git mendeteksi dua perubahan yang saling bertentangan pada baris yang sama dan menandainya sebagai merge conflict.

### Pertanyaan 3
#### Jelaskan perbedaan dari "rebase --continue", "rebase --skip", dan rebase "--abort"!
Saat melakukan rebase, git akan mencoba menerapkan setiap commit dari branch yang sedang di-rebase satu per satu ke atas HEAD dari branch tujuan. Dalam kasus praktikum ini, perintah `git rebase tutorial6-rebase-1` pada branch tutorial6-rebase-2 akan mencoba untuk menambahkan commit-commit dari tutorial6-rebase-2 di atas commit-commit milik `tutorial6-rebase-1`. Ketika terjadi konflik, proses rebase akan terhenti, dan kita akan mendapati 3 opsi.
* rebase --continue. Mencoba untuk melanjutkan proses rebase. Ketika konflik telah kita resolve, perintah ini akan mencoba menjalankan ulang proses rebase yang gagal.
* rebase --skip. Kita dapat memilih untuk melewati commit yang menghasilkan konflik pada proses rebase.
* rebase  --abort. Menghentikan proses rebase secara keseluruhan.

### Pertanyaan 4
#### Apa perbedaan Git Merge dengan Git Rebase?
Git merge akan mencoba menggabungkan dua branch sehingga kedua branch tersebut menyatu dan memiliki satu HEAD yang sama. Proses ini membuat riwayat commit dari kedua branch tetap dipertahankan sehingga hasil akhirnya akan menampilkan percabangan yang kemudian bergabung kembali. Oleh karena itu, hasil visualisasi dari git merge akan tampak paralel.

Di sisi lain, git rebase bekerja dengan cara meletakkan commit dari suatu branch di atas commit branch lain. Dengan demikian, hasil riwayat commit akan tampak linear tanpa percabangan, karena commit-commit lama "dipindahkan" dan disusun ulang di atas branch tujuan rebase.

Perhatikan ilustrasi berikut ini. Ilustrasi berikut didapatkan dengan menjalankan perintah `git log --oneline --graph --decorate --all` (saya menyimpan perintah dengan alias sehingga pada screenshot perintah tersebut dijalankan dengan git lg)
![Ilustrasi](image-2.png)
Keterangan:
   Box merah: Ilustrasi rebase
   Box biru: Ilustrasi merge

### Pertanyaan 5
#### Mengapa hal pada langkah no 4 bisa terjadi?

Hal pada langkah 4 terjadi karena kita mencoba untuk berpindah branch tanpa melakukan commit meskipun terdapat perubahan yang terjadi. Git melarang perpindahan branch tanpa commit karena melakukan hal tersebut akan menghapus seluruh perubahan yang ada (yang belum dicommit) pada branch. Hal ini tentunya bukan hal yang ingin dilakukan pada sebagian besar kasus. 

#### Mengapa git stash menjadi solusinya?

`git stash` menjadi solusi karena perintah stash akan menyimpan perubahan yang kita lakukan dalam bentuk stack. Artinya, perubahan yang belum kita commit tidak akan hilang, melainkan disimpan sementara (dalam sebuah stack). Apabila kita ingin mengambil perubahan terakhir yang telah kita simpan pada stash, kita dapat menjalankan perintah `git stash pop`. 

#### Bagaimana jika kita tidak melakukan git stash pop?
Jika kita tidak menjalankan perintah `git stash pop`, maka perubahan yang baru tersimpan pada stash tidak akan teraplikasikan  


### Pertanyaan 6
#### Sebutkan dan jelaskan tiga tipe git reset!

* git reset --hard <commit-id>
Perintah ini menghapus commit secara total. Commit yang dihapus akan hilang sepenuhnya dari riwayat, staging area, maupun file lokal. Kondisinya akan kembali seperti sebelum commit tersebut pernah dibuat, seolah-olah commit itu tidak pernah ada.

* git reset --soft <commit-id>
Perintah ini menghapus commit dari riwayat, tetapi perubahan dari commit tersebut masih tersimpan di staging area. Artinya, kondisinya akan kembali seperti setelah menjalankan git add, seolah commit yang dihapus baru saja distaging.

* git reset --mixed <commit-id>
Perintah ini menghapus commit dari riwayat dan juga dari staging area, tetapi perubahan file-nya masih ada di lokal. Kondisinya akan kembali seperti sebelum menjalankan git add, di mana perubahan masih ada namun belum distaging.

### Pertanyaan 7
#### Apa itu git revert? 
`git revert` merupakan perintah dalam Git yang digunakan untuk membatalkan perubahan dari suatu commit dengan cara membuat commit baru yang berisi kebalikan dari commit yang ingin dibatalkan. Dengan cara ini, riwayat commit tetap terjaga dan tidak ada commit yang dihapus. 

#### Apa bedanya dengan git reset?
`git reset` menghapus commit dengan cara mengubah posisi HEAD dan index secara langsung. Dengan demikian, `git reset` memodifikasi riwayat commit secara langsung. Di sisi lain, `git revert` membatalkan commit dengan membuat commit baru sehingga riwayat commit tetap terjaga.


### Pertanyaan 8
#### Grafik Git Flow dan branching pada tutorial
![Git flow tutorial](git-flow.jpg)

Pada gambar tersebut terdapat branch main (dalam kasus tutorial ini lebih tepatnya branch feat/tutorial-6, tapi anggap saja main agar mirip skenario dunia nyata), development sebagai branch tempat pengintegrasian fitur, dan dua branch feature berupa feature-a dan feature-b. Pada gambar terlihat bahwa feature-a melakukan merging ke development. Meskipun dalam flow feature-b terlihat seperti branching, tetapi sebenarnya feature-b melakukan pull rebase dan terjadi konflik. Dalam kasus ini, rebase dapat membuat commit terlihat linear, tetapi karena konflik maka konflik perlu diresolve dan baru merge dapat dilakukan.     

### Pertanyaan 9
#### Skenario kerja repo frontend Git Flow dan branching pada untuk tugas akhir (5 orang A-E)

Terdapat 5 modul pada tugas akhir APAP. Oleh karena itu, masing-masing orang akan memiliki branch untuk mendevelop aplikasi sesuai branch feature masing-masing. Kita dapat membuat branching sebagai berikut

* main => branch utama yang berisi versi program paling stabil dan siap untuk dideploy ke produksi 
* release => branch transisi antara development dan main, digunakan untuk melakukan uji coba deploy dan memastikan tidak ada bug sebelum rilis resmi
* development => branch tempat pengintegrasian seluruh fitur dari setiap anggota sebelum diuji di branch release.
* feat/vehicle-rental => branch program untuk pengembangan modul vehicle rental (anggap anggota A)
* feat/tour-package => branch program untuk pengembangan modul tour package (anggap anggota B)
* feat/flight=> branch program untuk pengembangan modul flight (anggap anggota C)
* feat/accommodation=> branch program untuk pengembangan modul accommodation (anggap anggota D)
* feat/insurance => branch program untuk pengembangan modul insurance (anggap anggota E)

Berikut ini adalah flow kerja utama yang akan paling sering dilakukan:
* Pull 
Sebelum memulai pekerjaan harian, setiap anggota perlu memastikan bahwa kode di branch lokal sudah mengikuti perubahan terbaru dari branch pusat (development atau branch fitur masing-masing). Sebaiknya Langkah ini dilakukan dengan rebase (`git pull --rebase <branch>`) agar commit lokal diletakkan di atas commit terbaru dari remote. Dengan menggunakan rebase, riwayat commit tetap rapi dan linear, serta meminimalkan konflik merge yang tidak perlu. Penanganan konflik akibat pull kemudian dapat diselesaikan dengan
```bash
git add .
git rebase --continue
```

* Commit dan Push
Setelah melakukan perubahan pada modul masing-masing, anggota melakukan commit dan push ke branch fitur mereka.
Konvensi commit message menggunakan format <type>(<scope>): <message> agar konsisten dan mudah dibaca oleh anggota lain.
dll

* Merge
Setelah satu fitur selesai dikembangkan dan diuji secara lokal, setiap anggota dapat membuat Merge Request (MR) dari branch fitur mereka ke branch development.

Maka dari itu, kita dapat membayangkan skenario kerja sebagai berikut 
* Branch dari main ke development
* Setiap anggota (A–E) kemudian membuat branch baru dari development sesuai dengan modul masing-masing
* Masing-masing anggota mengembangkan modul mereka di branch tersebut dan melakukan commit secara berkala untuk menjaga riwayat perubahan yang jelas.
* Misalnya, orang A menyelesaikan fitur terlebih dahulu. Ia melakukan git pull --rebase origin development untuk memastikan branch-nya mengikuti perkembangan terbaru, lalu melakukan push ke remote dan membuat Merge Request (MR) ke branch development
* Setelah dilakukan code review dan disetujui oleh tim, MR tersebut di-merge ke development.
* Anggota lain (B–E) juga akan melakukan langkah serupa hingga seluruh modul terintegrasi. Jika ada konflik, mereka menyelesaikannya pada branch masing-masing sebelum melakukan push ulang.
* Setelah semua fitur digabungkan dengan stabil di development, branch tersebut akan di-merge ke release untuk tahap uji coba dan pengujian akhir sebelum rilis.
* Jika tidak ditemukan bug, maka release akhirnya di-merge ke main sebagai versi final yang siap untuk dideploy ke produksi.

Ilustrasi

![Git Flow kelompok](git-flow-kelompok.png)
