# MAMBO KASIR — Lingkungan Pengujian

Repositori ini adalah salinan uji aplikasi dari `Abazahra/Mamabo-Kasir`.

- URL uji: https://abazahra.github.io/Mambo-PWA-Test/
- Sumber aplikasi: repositori Mamabo-Kasir
- Lingkungan data: wajib menggunakan proyek Supabase pengujian tersendiri.
- Kode uji tidak boleh memakai konfigurasi Supabase produksi secara otomatis.
- Jangan memasukkan service_role key atau secret key ke aplikasi browser.
- Perubahan di repositori ini tidak mengubah repositori utama.

## Catatan
Aplikasi dapat dimuat sebagai PWA dan menggunakan IndexedDB lokal. Login Owner Cloud, pairing perangkat, dan sinkronisasi lintas perangkat baru dapat diuji setelah Project URL serta publishable/anon key Supabase khusus pengujian dikonfigurasi.
