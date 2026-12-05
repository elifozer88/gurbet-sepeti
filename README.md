<div align="center">

# 🧺 Gurbet Sepeti

**Almanya'daki Türkler için market etiketini okuyan, Türkçeye çeviren ve içeriği kontrol eden mobil uygulama.**

*İnternet gerektirmez · Fotoğraflar telefondan çıkmaz · Android ve iOS*

[Türkçe](#türkçe) · [English](#english)

</div>

---

## Türkçe

### Neden?

Almanya'da market alışverişinde paketin arkasındaki **"Zutaten"** listesini okumak zor.
Çölyak hastası biri için *Gerstenmalzextrakt*, domuz eti yemeyen biri için *Gelatine* ya da
*E 471* gibi kelimeler, ürünü alıp almamaya karar verirken kritik. Gurbet Sepeti bu listeyi
kameranla okur, her maddeyi Türkçeye çevirir ve senin hassasiyetine göre işaretler.

### Nasıl çalışır?

1. 📷 **Tara**: İçindekiler listesini kameradaki çerçeveye al ve çek (veya galeriden seç).
2. 🔤 **Oku**: Yazı cihazın içinde, internetsiz okunur. Fotoğraf bulanık veya parlıyorsa uygulama uyarır.
3. 🧾 **Maddelere ayır**: Liste tek tek bileşenlere bölünür; yüzdeler, alt bileşenler ve "iz miktarda içerebilir" notları ayrılır.
4. 🇹🇷 **Çevir**: Her madde Türkçeye çevrilir; Almanca orijinali hemen altında durur.
5. ✅ **Kontrol et**: Profilindeki hassasiyetlere göre *uygun / şüpheli / uygun değil* sonucu (geliştiriliyor).

<!-- Ekran görüntüleri: ekranlar/ klasörüne eklenince aşağıdaki satırlar açılacak -->
<!--
<p align="center">
  <img src="ekranlar/tarama.png" width="240" alt="Tarama ekranı">
  <img src="ekranlar/maddeler.png" width="240" alt="Madde madde çeviri">
  <img src="ekranlar/profil.png" width="240" alt="Profil ve çeviri paketi">
</p>
-->

### Öne çıkanlar

- **Tamamen çevrimdışı**: Metin tanıma ve Almanca→Türkçe çeviri telefonda çalışır. Çeviri paketi (~60 MB) bir kez indirilir.
- **Gizlilik**: Hesap yok, sunucu yok. Çekilen fotoğraflar hiçbir yere gönderilmez.
- **Orijinal her zaman görünür**: Otomatik çeviri yanılabilir; karar için Almanca metin esas alınır.
- **Üç dil**: Arayüz Türkçe, İngilizce ve Almanca. Açık ve koyu tema.
- **Erişilebilir**: Büyük dokunma alanları, ekran okuyucu etiketleri, yüksek kontrast.

### Durum

🚧 **Geliştirme aşamasında**: henüz mağazalarda yok.

| Aşama | Durum |
|---|---|
| Kamera, galeri, izinler | ✅ |
| Cihaz içi metin tanıma + kalite uyarısı | ✅ |
| İçindekiler listesini maddelere ayırma | ✅ |
| Cihaz içi DE→TR çeviri, madde madde gösterim | 🧪 Cihaz testinde |
| Çölyak ve domuz ürünleri sözlükleri | 📝 Diyetisyen onayı bekliyor |
| Kural motoru: uygun / şüpheli / uygun değil | ⏳ Planlandı |
| Almanya'da 5 kişiyle iç test | ⏳ Planlandı |
| Google Play iç test · TestFlight | ⏳ Planlandı |

### Sağlık uyarısı

> Gurbet Sepeti bir **yardımcı araçtır**, tıbbi tavsiye vermez. Metin tanıma ve otomatik çeviri
> hata yapabilir; üreticiler tarifleri değiştirebilir. Ciddi alerjin veya çölyak hastalığın varsa
> son kararı her zaman paketteki orijinal etikete ve doktoruna/diyetisyenine göre ver.
> Uygulamadaki sözlükler yayından önce bir diyetisyen tarafından onaylanacaktır.

### Teknoloji

Flutter (Dart) · Google ML Kit, cihaz içi Text Recognition ve Translation · Material 3 · Android ve iOS

### Kaynak kod

Uygulamanın kaynak kodu şimdilik gizlidir; bu depo yalnızca projeyi tanıtır.
Geri bildirim, öneri veya iş birliği için bu depoda bir **Issue** açabilirsin.

---

## English

**Gurbet Sepeti** ("expat basket") is a mobile app for Turkish speakers living in Germany. It reads the
German ingredients list (*Zutaten*) on grocery packaging with the camera, translates every item into
Turkish while keeping the German original visible, and flags ingredients that matter for the user's
dietary needs: **celiac disease (gluten)** and **pork-derived ingredients** in the first version.

- **Fully offline**: on-device text recognition and German→Turkish translation (Google ML Kit).
- **Private by design**: no account, no server; photos never leave the phone.
- **Original always shown**: machine translation can be wrong, so the German text stays authoritative.
- **Trilingual UI** (Turkish, English, German), light and dark themes, accessibility built in.

**Status:** in active development, not yet in app stores. Camera, OCR, quality hints and ingredient
parsing are done; item-by-item translation is in device testing; the dietary dictionaries await review by
a dietitian before the rule engine ships.

**Disclaimer:** this app is an aid, not medical advice. Always check the original label and consult your
doctor or dietitian.

**Source code:** the app's code is private for now; this repository is a project showcase. Feedback and
collaboration requests are welcome via Issues.

---

<div align="center">
<sub>© 2026 Elif Özer. Tüm hakları saklıdır / All rights reserved.</sub>
</div>
