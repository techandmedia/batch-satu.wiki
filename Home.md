Jika akses terhadap server terbatas dan Anda tidak dapat melakukan metode SSR pada hosting yang Anda miliki, Anda dapat melakukan ekspor aplikasi SPA atau SSR ke multiple file html, css dan js biasa dengan menggunakan metode ekspor.

Berikut cara melakukan ekspor pada NextJS:
1. Buka file next.config.js pada root folder aplikasi Anda
2. Tambahkan modul berikut di file tersebut
```js
exportPathMap: function() {
  return {
    "/": { page: "/" },
    "/login": { page: "/login" },
    "/contact": { page: "/contact" },
    "/dashboard": { page: "/dashboard" },
    "/about": { page: "/about" }
  };
}
```
3. Sesuaikan masing-masing path dengan kebutuhan
4. Perhatikan 2 script berikut di pacakage.json
```json
{
  "scripts": {
    "build": "next build",
    "export": "next export"
  }
}
```
5. Lakukan perintah berikut di terminal
> yarn build

> yarn export

atau
> npm run build

> npm run export
6. Maka akan tercipta folder out di root folder aplikasi Anda
7. Install serve sebagai web server sederhana pada komputer Anda jika belum ada
> npm install -g serve
8. Jalankan aplikasi Anda dengan perintah berikut
> serve -s out
9. Silahkan buka aplikasi Anda dengan mengetikan alamat berikut [http://localhost:5000/](http://localhost:5000/) pada browser Anda