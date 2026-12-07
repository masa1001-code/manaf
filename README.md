# MANAF Studio — Portal Cloud, Google Drive & Google Sheets

Portal penyimpanan file pelanggan di **Google Drive** dan pencatatan booking + laporan aktivitas otomatis di **Google Sheets**, siap deploy ke **Vercel** lewat **GitHub**.

---

## Cara Setting Paling Simpel (3 Langkah)

### 1. Buat Folder Drive & Google Sheets
1. Buat folder `MANAF_STUDIO_STORAGE` di [Google Drive](https://drive.google.com/). Salin **link URL-nya** (boleh langsung link penuhnya, tidak perlu potong ID).
2. Buat Spreadsheet kosong di [Google Sheets](https://sheets.google.com/). Salin **link URL-nya**.
   *(Tab `Folder_Access`, `Bookings`, `Settings`, dan `Laporan` akan dibuat otomatis oleh sistem).*

---

### 2. Deploy ke Vercel Dulu
1. Upload/push folder ini ke **GitHub**.
2. Buka [Vercel](https://vercel.com/) → **Add New Project** → pilih repo GitHub Anda → klik **Deploy**.
3. Catat alamat website Vercel Anda (misal: `https://manaf-studio.vercel.app`).

---

### 3. Hubungkan Google (Tanpa OAuth Playground)
1. Buka [Google Cloud Console](https://console.cloud.google.com/) → buat project → aktifkan **Google Drive API** & **Google Sheets API** di menu **Library**.
2. Masuk ke **Credentials → Create Credentials → OAuth client ID** *(Web application)*:
   - Jika diminta **OAuth consent screen**, pilih **External**, isi nama app, lalu tambahkan email Gmail Anda di **Test users**.
   - Di **Authorized redirect URIs**, isi:
     `https://<DOMAIN-VERCEL-ANDA>/api/app`
   - Salin **Client ID** & **Client Secret**.
3. Di Vercel project Anda → **Settings → Environment Variables**, isi 5 variabel ini:
   - `ADMIN_CODE` = `ADMIN123` *(kode login admin)*
   - `GOOGLE_DRIVE_ROOT_FOLDER_ID` = *(paste link folder Drive dari Langkah 1)*
   - `GOOGLE_SPREADSHEET_ID` = *(paste link Google Sheets dari Langkah 1)*
   - `GOOGLE_CLIENT_ID` = *(Client ID dari langkah 2)*
   - `GOOGLE_CLIENT_SECRET` = *(Client Secret dari langkah 2)*
4. Klik **Deployments → Redeploy** di Vercel.
5. Buka `https://<DOMAIN-VERCEL-ANDA>/api/app?setup=oauth` → klik **Login Google & Ambil Refresh Token** → salin token yang muncul ke Environment Variable `GOOGLE_REFRESH_TOKEN` di Vercel → **Redeploy** sekali lagi. Selesai!

> **Alternatif (Google Workspace / Shared Drive):** Jika memakai Service Account, cukup paste seluruh isi file `.json` ke 1 variabel `GOOGLE_CREDENTIALS` di Vercel, lalu Share folder Drive & Spreadsheet ke email Service Account sebagai **Editor**.
