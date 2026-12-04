# 9. Sınıf Sınav Hazırlık — çalışma notları (Claude Code için)

- **Ne:** MEB ÖDSGM konu soru dağılım tablolarına göre her ders ve yazılı için kazanım kazanım çalışma programı üreten statik web uygulaması (PWA). Resmî bir MEB uygulaması değildir. Genel anlatım `README.md`'de.
- **Yapı:** `index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`. Derleme adımı yok.
  - `data/9-sinif.json` — ders → sınav → senaryolar → kazanımlar, soru sayıları, sınav tarihleri
  - `content/<ders>/*.md` — soru setleri ve cevap anahtarları. Şu an 9 ders klasörü var: biyoloji, coğrafya, din kültürü, fizik, İngilizce, kimya, matematik, tarih, Türk dili ve edebiyatı. (README "şimdilik biyoloji" diyor; o satır eski.)
  - `app.js` içindeki `ICERIK` sabiti hangi derste hangi içerik dosyasının olduğunu tutar; yeni `.md` eklenince burası da güncellenir.
- **Sürüm:** `app.js`'deki `APP_VERSION` ile `sw.js`'deki `CACHE_NAME` (`sinav-hazirlik-v<sürüm>`) **birlikte** artırılır.
- **Dönem:** `app.js`'deki `VARSAYILAN_SINAV` şu anki sınav dönemini belirler; dönem değişince güncellenir.
- **Veri:** İlerleme işaretleri `localStorage`'da (`kaydet` / `oku`; anahtarlar `prog:<ders>:<sınav>:…`).
- **Veri güncelleme:** README'de anılan `araclar/ksdt_to_json.py` betiği bu depoda değil, kullanıcının bilgisayarında üst klasörde.
- **Yayın:** `vercel.json` var (`cleanUrls`, `/data` için kısa önbellek). Vercel'e bağlıysa `main`'e push yayın demektir.
- **Çalıştırma:** `npx serve .`
- **Dil:** Kullanıcıyla Türkçe konuş; arayüz ve içerik Türkçe.
