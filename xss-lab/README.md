Versi secure aman dari XSS karena menggunakan textContent, yang menampilkan input sebagai teks biasa tanpa mengeksekusi HTML atau JavaScript. Jadi, apapun yang dimasukkan pengguna—termasuk <script>—hanya ditampilkan, tidak dijalankan.

Pertanyaan Refleksi 
1. Mengapa <img onerror> bisa menjalankan JavaScript?

Atribut onerror adalah event handler bawaan HTML. Jika sebuah gambar gagal dimuat, browser akan mengeksekusi kode JavaScript yang ada di onerror. Jadi, penyerang bisa memanfaatkan ini untuk menyisipkan JS berbahaya tanpa <script>.

2. Perbedaan Stored XSS vs Reflected XSS dari perspektif attacker

Stored XSS: Input berbahaya disimpan di server (misal database atau komentar), kemudian dieksekusi setiap ada yang membuka halaman. Penyerang mendapat efek berulang tanpa interaksi korban.

Reflected XSS: Input berbahaya dikirim lewat URL atau form, dan langsung “dipantulkan” oleh server di respons. Penyerang biasanya perlu memancing korban klik link tertentu.

Intinya: Stored lebih berbahaya karena persisten; Reflected hanya aktif saat korban men-trigger link/form.

3. Mengapa HttpOnly cookie penting dalam konteks XSS?

Cookie dengan HttpOnly tidak bisa diakses oleh JavaScript. Jadi, jika ada XSS, script jahat tidak bisa mencuri session cookie, mengurangi risiko pencurian akun.

4. Menampilkan rich text dengan aman

Gunakan library sanitasi (misal DOMPurify) untuk men-strip script berbahaya, lalu masukkan konten sebagai HTML yang sudah dibersihkan. Jangan langsung pakai innerHTML tanpa sanitasi.

5. Kegunaan Content Security Policy (CSP) header

CSP adalah mekanisme keamanan yang membatasi sumber kode yang boleh dijalankan di halaman:

Bisa melarang inline JS (script-src 'self')

Mencegah loading script dari domain tak dipercaya

Membantu mitigasi XSS meskipun ada bug di kode aplikasi