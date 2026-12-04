# TİTCK Prensip Kararları – Atıf Stili ve Veri Giriş Rehberi (Zotero & Mendeley)

Bu depo (repository), **AMA 11. Baskı (American Medical Association)** standartları temel alınarak Türkçeye ve **TİTCK** (Türkiye İlaç ve Tıbbi Cihaz Kurumu) değerlendirme süreçlerine uyarlanmış **TİTCK Prensip Kararları** (`.csl`) atıf stilini ve veri giriş kurallarını içerir.

---

## 1. Kurulum

### Zotero (Önerilen – Tam Uyumlu)
1. Depodaki `TİTCK Prensip Kararları V0.1.csl` dosyasını bilgisayarınıza indirin.
2. Zotero'yu açın ve **Düzenle (Edit) > Ayarlar (Settings)** *(Mac için Zotero > Settings)* menüsüne girin.
3. **Alıntı (Cite)** sekmesine geçin ve stil listesinin altındaki **`+`** butonuna tıklayın.
4. İndirdiğiniz `TİTCK Prensip Kararları V0.1.csl` dosyasını seçin.
5. Word veya Google Dokümanlar'daki Zotero eklentisinde **Document Preferences** üzerinden **TİTCK Prensip Kararları** stilini seçin.

### Mendeley Reference Manager
1. Mendeley'i açın ve üst menüden **Citation Style > More Styles > Custom** sekmesine gidin.
2. Aşağıdaki **Raw** (ham) GitHub URL'sini kopyalayıp yapıştırın ve **Update** butonuna tıklayın:

`https://raw.githubusercontent.com/faruk-ozdemir-titck/Prensip/refs/heads/main/T%C4%B0TCK%20Prensip%20Kararlar%C4%B1%20V0.1.csl`

3. Word'deki **Mendeley Cite** eklentisinden **TİTCK Prensip Kararları** stilini seçin.

---

## 2. KÜB / KT / SmPC / PI Belgeleri Veri Giriş Rehberi

Ürün **Kısa Ürün Bilgisi (KÜB)**, **Kullanma Talimatı (KT)**, **SmPC** veya **Prescribing Information (PI)** belgeleri **yalnızca `Rapor` (`Report`)** kaynak türü üzerinden girilmelidir.

### Hedeflenen Standart Kaynakça Çıktısı
> Parol 500 mg Tablet [Kısa Ürün Bilgisi]. Atabay Kimya San. ve Tic. A.Ş. TİTCK tarafından 12 Ekim 2025 tarihinde yayımlandı. Erişim tarihi: 4 Aralık 2026. https://www.titck.gov.tr/...

---

### A. Zotero Alan Eşleştirmesi

Yeni kayıt eklerken yeşil **`+`** butonundan **Rapor (Report)** türünü seçin ve alanları aşağıdaki gibi doldurun:

| Zotero Alan Adı (TR / EN) | Girilecek Veri | Örnek Giriş |
| :--- | :--- | :--- |
| **Öğe Türü** *(Item Type)* | **Rapor** *(Report)* | `Rapor` |
| **Başlık** *(Title)* | İlacın Ticari Adı ve Dozu *(İsteğe bağlı parantez içinde etkin madde)* | `Parol 500 mg Tablet` veya `Keytruda (pembrolizumab)` |
| **Yazar** *(Author)* | **BOŞ BIRAKIN** | *(Boş bırakılacak; firma adı buraya yazılmaz)* |
| **Rapor Türü** *(Report Type)* | Belge Türü | `Kısa Ürün Bilgisi` veya `Kullanma Talimatı` *(Yabancı ise: `Prescribing Information` / `Summary of Product Characteristics`)* |
| **Kurum** *(Institution)* | Ruhsat Sahibi Firma Tam Adı | `Atabay Kimya San. ve Tic. A.Ş.` |
| **Dizi Başlığı** *(Series Title / Series)* | Onaylayan Sağlık Otoritesi | `TİTCK` *(veya `FDA`, `EMA`, `PMDA`)* |
| **Tarih** *(Date)* | Belgenin Onay / Yayımlanma Tarihi *(YYYY-AA-GG)* | `2025-10-12` |
| **URL** | Belgenin Doğrudan Bağlantısı | `https://www.titck.gov.tr/...` |
| **Erişim Tarihi** *(Accessed)* | Belgeye Erişilen Tarih *(YYYY-AA-GG)* | `2026-12-04` |

> **Önemli Not (Zotero):** **Yazar (Author)** alanını mutlaka boş bırakın. Firma adı bu alana yazılırsa sistem kişi adı gibi kısaltma yapmaya çalışır. Firma adı yalnızca **Kurum (Institution)** alanına yazılmalıdır.

---

### B. Mendeley Alan Eşleştirmesi

Mendeley'de **Report** türü seçildiğinde onaylayan otoriteyi yazabileceğiniz `Series` kutucuğu arayüzde gizlidir. Bu bilgiyi en alttaki **Extra** alanına yazmanız gerekir:

| Mendeley Alan Adı | Girilecek Veri | Örnek Giriş |
| :--- | :--- | :--- |
| **Reference Type** | **Report** | `Report` |
| **Title** | İlacın Ticari Adı ve Dozu | `Parol 500 mg Tablet` |
| **Authors** | **BOŞ BIRAKIN** | *(Boş bırakılacak)* |
| **Type** *(Report Type)* | Belge Türü | `Kısa Ürün Bilgisi` veya `Kullanma Talimatı` |
| **Institution** | Ruhsat Sahibi Firma Tam Adı | `Atabay Kimya San. ve Tic. A.Ş.` |
| **Year / Date** | Belgenin Yayımlanma Tarihi | `2025-10-12` *(veya sadece yıl: `2025`)* |
| **URL** | Belgenin Doğrudan Bağlantısı | `https://www.titck.gov.tr/...` |
| **Date Accessed** | Belgeye Erişilen Tarih | `2026-12-04` |
| **Extra** *(Zorunlu)* | Onaylayan Otorite Kodu | `collection-title: TİTCK` *(veya `collection-title: FDA` / `EMA` / `PMDA`)* |

> **Önemli Not (Mendeley):** En alttaki **Extra** kutucuğuna tam olarak `collection-title: TİTCK` (veya ilgili otorite adı) yazılmadığında kaynakça çıktısında *"TİTCK tarafından ... tarihinde yayımlandı"* ibaresindeki kurum adı görünmez.

---

## 3. Sık Yapılan Hatalar ve Kontrol Listesi

* **Firma Adının Yazar Olarak Girilmesi:** Ruhsat sahibi firma adı `Yazar (Author)` alanına değil, `Kurum (Institution)` alanına yazılmalıdır.
* **Tarih Formatı:** Gün-ay-yıl bilgilerinin doğru çevrilebilmesi için tarih alanlarına `YYYY-AA-GG` (ör. `2025-10-12`) formatında veri girilmelidir.
* **Türkçe Karakter Kodlaması:** `.csl` dosyası üzerinde düzenleme yapılırsa dosya mutlaka **UTF-8** kodlamasıyla kaydedilmelidir.

---

## 4. Resmi Otorite Ürün Bilgisi (KÜB / Label / SmPC) Arama Portalları

* **Türkiye (TİTCK):** [TİTCK KÜB / KT Listesi](https://www.titck.gov.tr/kubkt)
* **ABD (FDA):**
  * [Drugs@FDA (Onay Geçmişi ve Resmi Label PDF'leri)](https://www.accessdata.fda.gov/scripts/cder/daf/)
  * [DailyMed (NIH – Güncel Ürün Bilgileri / SPL)](https://dailymed.nlm.nih.gov/dailymed/)
* **Avrupa Birliği (EMA):** [EMA Medicines (EPAR ve SmPC Arama)](https://www.ema.europa.eu/en/medicines)
* **Japonya (PMDA):** [PMDA Approved Products / Package Inserts (İngilizce)](https://www.pmda.go.jp/english/review-services/reviews/approved-information/drugs/0001.html)
