# Besinom

Besinom, Türkçe ve çevrimdışı çalışabilen bir beslenme rehberi için açık kaynak referans uygulamasıdır. Kural tabanlı analiz, tarif seçimi ve kaynak gösterimi tarayıcıda incelenebilir ve yeniden kullanılabilir.

- Herkese açık ve ücretsiz: reklam yok, üyelik yok, kart istenmez.
- Analiz motoru cihazda çalışır. Ayrı web teslimat formu, kullanıcı açıkça seçerse alerjen adlarını da isteğe ekleyebilir (bkz. [Sunucuya bağlı parçalar](#sunucuya-bağlı-parçalar)).
- Kural tabanlı ve deterministiktir: aynı girdi her zaman aynı sonucu verir, her öneri kaynağıyla gösterilir.
- Bu depo tarayıcıda çalıştırılabilir bir referans uygulaması içerir; App Store sürümünün yayın hattı ayrıdır.

> **Tıbbi uyarı.** Besinom tıbbi teşhis, tedavi ya da reçete sunmaz. Çıktılar olası beslenme öncelikleridir, hastalık tanısı değildir. Şikâyetiniz varsa hekime danışın.

## For contributors

Besinom is an Apache-2.0 reference implementation of a Turkish-language nutrition guide. Its rule-based analysis runs on the device without a model API or account. This repository contains the runnable web reference, recipe data and regression tests; it is not the App Store release pipeline. The optional web delivery flow is separate from the analysis and is not needed to run or test the reference locally.

Run the checks with Node.js 22 (`npm run kontrol` and `npm test`). To try the web interface, run `python -m http.server 8080 --directory www` from the repository root and visit `http://localhost:8080`. Use synthetic inputs only. Please do not include any real health information in issues, screenshots, fixtures or pull requests. See the [contribution guide](CONTRIBUTING.md) for source and review requirements.

## Hızlı başlangıç

Uygulama derleme adımı olmayan düz HTML, CSS ve JavaScript'tir. Çalıştırmak için `www/` klasörünü herhangi bir statik sunucuyla açmak yeter:

```bash
git clone https://github.com/uysalfaruk19/besinom.git
cd besinom
npx serve www          # ya da: cd www && python -m http.server 8080
```

Dosyalar kök yoldan (`/besinai-js/...`) yüklendiği için `index.html` dosyasını çift tıklayarak açmak çalışmaz; statik sunucu gerekir.

Değişiklikten sonra denetimi ve testleri çalıştırın (Node 22, ek paket gerekmez):

```bash
npm run kontrol   # sözdizimi, tarif verisi, dosya bütünlüğü
npm test          # analiz motoru ve güvenlik kuralı testleri
```

## Sunucuya bağlı parçalar

Uygulamanın kendisi çevrimdışı çalışır, ama bazı bağlantılar yayındaki siteye (yemekhaneci.com.tr) gider ve bu depoda karşılığı yoktur:

- **"Menümü pişirip getirin" formu.** Ad, telefon, ilçe/adres, kişi ve gün sayısını, kullanıcı onay kutusunu işaretleyip gönderirse `/api/v1/besinai-lead` adresine yollar. Tahlil değerleri, belirtiler ve analiz sonucu bu forma eklenmez. Kullanıcı ayrıca “Alerjilerimi talebe ekle” kutusunu işaretlerse alerjen adları istek verisine eklenir; yapılandırılmışsa açılan WhatsApp mesaj taslağında da yer alabilir. iOS uygulamasında form hiç gösterilmez; düğme doğrudan sitedeki formu açar. Bu uç nokta sitede çalışır; depodan yerel çalıştırınca form hata verir.
- **Üst menü ve yasal metin bağlantıları** (Kalori Hesapla, Rehberler, Nasıl çalışır?, Aydınlatma Metni) sitedeki sayfalara gider.

Kendi kopyanızı yayınlıyorsanız bu bağlantıları kendi adresinizle değiştirin ya da kaldırın.

## Depo düzeni

| Yol                                  | İçerik                                                                      |
| ------------------------------------ | --------------------------------------------------------------------------- |
| `www/index.html`                     | Tek sayfa: sihirbaz adımları, kaynaklar ekranı, alt menü                    |
| `www/besinai-js/besinai-data.js`     | Bilgi tabanı: besinler, belirtiler, tahlil eşikleri, kaynak tablosu (`SRC`) |
| `www/besinai-js/besinai-engine.js`   | Analiz motoru: sinyalleri ağırlıklandırır, öncelikleri dört gruba ayırır    |
| `www/besinai-js/besinai-safety.js`   | Güvenlik kuralları: otomatik önerilmeyecek durumlar, yüksek risk uyarıları  |
| `www/besinai-js/besinai-menu.js`     | Menü üretimi, tarif seçimi, paylaşım ve PDF                                 |
| `www/besinai-js/besinai-feedback.js` | Takip, hatırlatıcılar, geri besleme döngüsü                                 |
| `www/besinai-js/besinai-ai.js`       | Serbest metinden sinyal çıkarma (yerel, ağ çağrısı yok)                     |
| `www/besinai-data/tarifler.txt`      | Tarif derlemi (JSON dizisi, 491 tarif)                                      |
| `ios/`                               | Capacitor iOS projesi                                                       |
| `scripts/kontrol.mjs`                | Sözdizimi, veri ve dosya bütünlüğü denetimi                                 |
| `scripts/link-kontrol.mjs`           | Kaynak bağlantılarının erişilebilirlik denetimi                             |
| `tests/`                             | Analiz motoru ve güvenlik kuralı testleri (`npm test`)                      |
| `www/besinai-sw.js`                  | Web sürümü için çevrimdışı önbellek (service worker)                        |

Dosya adlarındaki `besinai` öneki projenin ilk adından kalmıştır; ürünün adı Besinom'dur.

## Android derlemesi

Android Studio gerekir.

```bash
npm install
npx cap sync android
npx cap open android
```

İmzalama anahtarını depoya koymayın. Play Store yayını için adımlar [docs/yayin-adimlari.md](docs/yayin-adimlari.md) dosyasında.

## Belgeler

- [Gizlilik politikası taslağı](docs/gizlilik-politikasi.md)
- [Teslimat talebi aydınlatma ve açık rıza metni taslağı](docs/aydinlatma-metni-teslimat.md)
- [App Store metinleri ve gizlilik etiketi](docs/app-store.md)
- [Depo dışında yapılacaklar](docs/yayin-adimlari.md)

## iOS derlemesi

Mac ve Xcode gerekir.

```bash
npm install
npx cap sync ios
npx cap open ios
```

Depodaki Xcode projesinde imzalama bilgisi boştur. Kendi cihazınızda denemek için Xcode'da kendi ekibinizi ve kendi paket kimliğinizi seçin. App Store'daki resmî sürüm bu depodan değil, bakımcının imzalama hattından yayınlanır.

## Katkı

Hata bildirimi, yeni tarif, kaynak güncellemesi, çeviri ve kod katkısı kabul edilir. Nasıl başlayacağınız [CONTRIBUTING.md](CONTRIBUTING.md) dosyasında yazıyor. Sağlık bilgisi içeren her değişiklik için kaynak göstermek zorunludur. Her katkı bakımcı onayıyla birleştirilir; web ve App Store sürümleri yalnız bakımcılar tarafından yayınlanır.

Başlamak için uygun bilinen eksikler:

- Erişilebilirlik: sentetik bir örnekle, dar ekranda ve yalnız klavyeyle gezilemeyen bir adımı belgeleyin.
- Test kapsamı: sentetik girdilerle çevrimdışı açılış veya aynı girdinin aynı analiz sonucunu üretmesi için bir regresyon testi önerin.
- Veri ve belgeler: tarif kaynağı ile ilgili veri satırı arasındaki izlenebilirliği iyileştirin veya İngilizce katkı yönergelerini geliştirin.

## Lisans ve marka

Kod ve içerik [Apache License 2.0](LICENSE) ile lisanslıdır.

"Besinom" adı ve logosu lisansın kapsamında değildir (Apache 2.0, madde 6). Kodu çatallayıp kendi uygulamanızı yayınlayabilirsiniz; bunu farklı bir ad ve logoyla yapmanız gerekir.

Bilgi tabanındaki beslenme bilgileri, `www/besinai-js/besinai-data.js` içindeki kaynak tablosunda listelenen kurumların yayınlarına dayanır; bu yayınların hakları kendi sahiplerine aittir.
