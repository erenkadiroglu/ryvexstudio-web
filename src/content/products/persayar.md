---
name: "PerSayar"
type: app
status: coming-soon
tagline:
  tr: "Okey ıstakanızı kamerayla tarayın; perlerinizi ve elinizi açıp açamayacağınızı anında görün."
  en: "Scan your Okey rack with the camera and instantly see your sets and whether you can open your hand."
color: "#9A5A2B"
icon: ../../assets/products/persayar.png
screenshots:
  - src: ../../assets/screenshots/persayar/01-seri.png
    alt: { tr: "Seri dizilmiş ıstaka: 103 puan, el açılabilir", en: "Rack sorted into runs: 103 points, the hand can open" }
  - src: ../../assets/screenshots/persayar/02-cift.png
    alt: { tr: "Çift dizilmiş ıstaka: 6 çift, el açılabilir", en: "Rack sorted into pairs: 6 pairs, the hand can open" }
  - src: ../../assets/screenshots/persayar/03-baraj.png
    alt: { tr: "Baraj Ayarları: seri ve çift barajı", en: "Threshold settings for runs and pairs" }
platforms: [android]
specs:
  offline: true
supportEmail: "support@ryvexstudio.com"
privacyUpdated: 2026-12-01
privacy:
  accountRequired: false
  tracking: true
  dataCollected:
    - data: { tr: "Istaka fotoğrafı (kamerayla çektiğiniz ya da galeriden seçtiğiniz)", en: "Rack photo (taken with the camera or chosen from your gallery)" }
      purpose: { tr: "Taşları tanımak. Fotoğraf telefonda işlenir, hiçbir yere gönderilmez ve uygulama tarafından saklanmaz.", en: "Recognising the tiles. The photo is processed on the phone, never sent anywhere and not kept by the app." }
      storage: device
    - data: { tr: "Istakadaki taşlar, okey, gösterge ve baraj ayarları", en: "Tiles on the rack, the okey, the indicator and threshold settings" }
      purpose: { tr: "Perleri denetlemek ve puanı hesaplamak. Yalnızca uygulama açıkken telefonun belleğinde durur; uygulama kapanınca silinir, hiçbir yere kaydedilmez.", en: "Checking sets and calculating the score. Kept only in the phone's memory while the app is open; erased when the app closes and never saved anywhere." }
      storage: device
    - data: { tr: "Günlük tarama sayacı (bugünün tarihi, yapılan ve reklamla kazanılan tarama sayısı, son geçiş reklamının zamanı)", en: "Daily scan counter (today's date, the number of scans made and earned by watching ads, the time of the last full-screen ad)" }
      purpose: { tr: "Ücretsiz sürümün günlük tarama hakkını ve reklam sıklığını uygulamak. Kişisel veri içermez; telefonda kalır, yedeklenmez ve uygulamayı kaldırınca silinir.", en: "Applying the free version's daily scan allowance and ad frequency. Contains no personal data; stays on the phone, is not backed up and is deleted when you uninstall the app." }
      storage: device
    - data: { tr: "Rastgele müşteri kimliği; satın alma kaydı (ürün, plan, fiyat ve para birimi, satın alma, deneme ve yenileme tarihleri, Google Play sipariş numarası); uygulama sürümü, Android sürümü, dil ve ülke; IP adresi", en: "Random customer ID; purchase record (product, plan, price and currency, purchase, trial and renewal dates, Google Play order number); app version, Android version, language and country; IP address" }
      purpose: { tr: "PerSayar PRO aboneliğini doğrulamak, satın alımları geri yüklemek ve abonelik sayılarını (aktif abone, deneme, gelir) toplu olarak görmek. Adınız, e-postanız, ödeme kartınız, fotoğraflarınız ya da taşlarınız bize ulaşmaz.", en: "Verifying your PerSayar PRO subscription, restoring purchases and seeing subscription totals (active subscribers, trials, revenue). Your name, email address, payment card, photos or tiles never reach us." }
      storage: server
    - data: { tr: "Ödeme bilgileri", en: "Payment details" }
      purpose: { tr: "Abonelik ödemesi. Ödemeyi Google Play alır; kart bilgileriniz uygulamaya ve bize hiç gelmez.", en: "Paying for the subscription. Google Play takes the payment; your card details never reach the app or us." }
      storage: server
    - data: { tr: "Reklam kimliği, uygulama etkileşimleri, tanılama verisi ve IP adresinden kaba konum", en: "Advertising ID, app interactions, diagnostics and approximate location from IP address" }
      purpose: { tr: "Ücretsiz sürümde reklam göstermek ve reklamların ölçümü. PRO'da reklam kütüphanesi hiç başlatılmaz.", en: "Showing ads in the free version and measuring them. With PRO the ad library is never started." }
      storage: server
  thirdParties:
    - name: "Google AdMob"
      purpose: { tr: "Ücretsiz sürümde reklam gösterimi. Avrupa Birliği, Birleşik Krallık ve İsviçre'de onayınız istenir; onay vermediğiniz ya da onay istenmeyen yerlerde (Türkiye dahil) yalnızca kişiselleştirilmemiş reklam istenir.", en: "Showing ads in the free version. Your consent is asked in the EU, the UK and Switzerland; where you don't consent, or where consent isn't asked (including Türkiye), only non-personalised ads are requested." }
      policyUrl: "https://policies.google.com/privacy"
    - name: "Google Play Billing"
      purpose: { tr: "Abonelik satın alma, ödeme, yenileme ve iptal. Google Play'in satın alma kütüphanesi ayrıca satın alma işleminin tanı kayıtlarını Google'a gönderir. Aboneliğinizi Google Play › Abonelikler'den yönetirsiniz.", en: "Buying, paying for, renewing and cancelling the subscription. Google Play's billing library also sends diagnostic logs of the purchase flow to Google. You manage the subscription in Google Play › Subscriptions." }
      policyUrl: "https://policies.google.com/privacy"
    - name: "RevenueCat"
      purpose: { tr: "Abonelik doğrulama (RevenueCat, Inc., sunucuları ABD'de). Uygulama size rastgele bir müşteri kimliği verir; telefon değiştirdiğinizde PRO'nun taşınabilmesi için bu kimlik Google hesabınızın cihaz yedeğinde (Google Block Store) saklanır.", en: "Subscription verification (RevenueCat, Inc., servers in the United States). The app gives you a random customer ID; so PRO can move with you to a new phone, this ID is kept in your Google account's device backup (Google Block Store)." }
      policyUrl: "https://www.revenuecat.com/privacy"
faq:
  - q: { tr: "Fotoğraflarım bir sunucuya gönderiliyor mu?", en: "Are my photos sent to a server?" }
    a: { tr: "Hayır. Taş tanıma tamamen telefonunuzda yapılır; fotoğraf hiçbir yere gönderilmez.", en: "No. Tile recognition happens entirely on your phone; the photo is never sent anywhere." }
  - q: { tr: "İnternet bağlantısı gerekiyor mu?", en: "Do I need an internet connection?" }
    a: { tr: "Tarama ve hesaplama internetsiz çalışır. İnternet yalnızca ücretsiz sürümdeki reklamlar ve PRO satın alma için kullanılır; fotoğraflarınız ve taşlarınız hiçbir zaman gönderilmez.", en: "Scanning and scoring work offline. The internet is used only for the ads in the free version and for buying PRO; your photos and tiles are never sent." }
  - q: { tr: "PerSayar ücretsiz mi?", en: "Is PerSayar free?" }
    a: { tr: "Evet. Puan hesaplama, elle taş girişi, per ve çift denetimi, baraj ve ceza her zaman ücretsiz ve sınırsızdır. Ücretsiz sürümde günde 10 tarama yapılır ve reklam gösterilir; hak bitince reklam izleyerek +5 tarama alabilirsiniz (günde en fazla 3 kez). PerSayar PRO aboneliği taramayı sınırsız yapar ve reklamları kaldırır.", en: "Yes. Scoring, manual tile entry, set and pair checks, thresholds and penalties are always free and unlimited. The free version gives 10 scans a day and shows ads; when they run out you can watch an ad for 5 more scans (up to 3 times a day). A PerSayar PRO subscription makes scanning unlimited and removes ads." }
  - q: { tr: "PRO'yu yeni telefonuma nasıl taşırım?", en: "How do I move PRO to a new phone?" }
    a: { tr: "Yeni telefonda aynı Google hesabıyla PerSayar'ı Google Play'den kurun; Hakkında › PerSayar PRO ekranında \"Satın alımları geri yükle\"ye dokunun. Abonelik Google Play hesabınıza bağlıdır.", en: "On the new phone, install PerSayar from Google Play with the same Google account and tap \"Restore purchases\" on the About › PerSayar PRO screen. The subscription belongs to your Google Play account." }
  - q: { tr: "Uygulama hangi izinleri istiyor?", en: "Which permissions does the app ask for?" }
    a: { tr: "Size sorulan tek izin kamera: ıstakanızı taramak için. Galeriden fotoğraf seçmek Android'in kendi fotoğraf seçicisiyle yapılır, bunun için depolama ya da medya izni istenmez. Reklam ve abonelik için Android'in sormadan verdiği internet, reklam kimliği ve Google Play satın alma izinleri kullanılır. Uygulama mikrofon, konum ve rehbere erişmez.", en: "The only permission you're asked for is the camera, to scan your rack. Picking a photo from the gallery uses Android's own photo picker, so no storage or media permission is asked for. For ads and the subscription, the app uses the internet, advertising ID and Google Play billing permissions, which Android grants without asking. The app does not use the microphone, location or contacts." }
  - q: { tr: "Kamera iznini reddedersem ne olur?", en: "What happens if I deny the camera permission?" }
    a: { tr: "Galeriden bir ıstaka fotoğrafı seçebilir ya da taşları Manuel Giriş ile elle ekleyebilirsiniz. İzni sonradan Ayarlar › Uygulamalar › PerSayar › İzinler'den açabilirsiniz.", en: "You can pick a rack photo from your gallery or add the tiles by hand with Manual entry. You can turn the permission on later in Settings › Apps › PerSayar › Permissions." }
  - q: { tr: "Verilerimi nasıl silerim?", en: "How do I delete my data?" }
    a: { tr: "Uygulama fotoğraf, ıstaka ya da ayar saklamaz, hesap da istemez; telefonda yalnızca günlük tarama sayacı durur. Tarama için çekilen fotoğraf işlem bitince geçici klasörde kalabilir; uygulamayı kaldırmak ya da Ayarlar › Uygulamalar › PerSayar › Depolama › Verileri temizle ikisini de siler. Abonelik kaydınızın silinmesi için gizlilik politikasındaki adımları izleyin; reklam kimliğinizi Android ayarlarından silebilirsiniz.", en: "The app keeps no photos, racks or settings and needs no account; only the daily scan counter stays on the phone. The photo taken for a scan may stay in a temporary folder after processing; uninstalling the app or Settings › Apps › PerSayar › Storage › Clear data removes both. To have your subscription record deleted, follow the steps in the privacy policy; you can delete your advertising ID in Android settings." }
  - q: { tr: "PerSayar bir kumar ya da şans oyunu mu?", en: "Is PerSayar a gambling or betting app?" }
    a: { tr: "Hayır. PerSayar, 101 Okey oynarken ıstakanızın puanını hesaplayan bir yardımcıdır. Oyun oynatmaz; para, bahis ya da ödül yoktur.", en: "No. PerSayar is a helper that calculates the score of your rack while you play 101 Okey. It does not run a game, and there is no money, betting or prize." }
  - q: { tr: "Bir taş yanlış tanınırsa ne yapabilirim?", en: "What if a tile is recognised wrongly?" }
    a: { tr: "Taşa dokunup düzeltebilir ya da Manuel Taş Ekle ile elle ekleyebilirsiniz.", en: "Tap the tile to correct it, or add it by hand with Add tile manually." }
  - q: { tr: "Hangi kuralları destekliyor?", en: "Which rules does it support?" }
    a: { tr: "Seri ve grup perleri ile çift gitmeyi denetler. Seri barajını (örneğin 101) ve çift barajını kendiniz ayarlarsınız.", en: "It checks runs, groups and pairs. You set the run threshold (for example 101) and the pairs threshold yourself." }
aboutEn: |
  PerSayar recognises the tiles on your Okey rack from a single photo. Take a picture with the camera or pick one from your gallery; the app finds your sets and pairs and shows whether you can open your hand.

  Recognition happens on your phone, with no server and no internet connection.
features:
  - title: { tr: "Akıllı tarama", en: "Smart scan" }
    text: { tr: "Istakayı kamerayla çekin ya da galeriden seçin; taşlar saniyeler içinde tanınır.", en: "Take a photo of your rack or pick one from the gallery; the tiles are recognised in seconds." }
    shot: 0
  - title: { tr: "Per ve çift denetimi", en: "Sets and pairs" }
    text: { tr: "Seri ve grup perleri ile çiftleri kurallara göre bulur.", en: "Finds runs, groups and pairs according to the rules." }
    shot: 1
  - title: { tr: "El açabilir mi?", en: "Can you open?" }
    text: { tr: "Elinizin barajı geçip geçmediğini anında gösterir.", en: "Shows at once whether your hand passes the threshold." }
    shot: 0
  - title: { tr: "Baraj ayarları", en: "Thresholds" }
    text: { tr: "Seri barajını (101 ya da yan) ve çift barajını masaya göre ayarlayın.", en: "Set the run threshold (101 or more) and the pairs threshold for your table." }
    shot: 2
  - title: { tr: "Okey ve gösterge", en: "Okey and indicator" }
    text: { tr: "Okey taşını seçin; hesaplar ona göre yapılır.", en: "Choose the okey tile and every calculation follows it." }
    shot: 0
  - title: { tr: "Telefonda çalışır", en: "Runs on your phone" }
    text: { tr: "Tanıma cihazda yapılır; internet ve sunucu gerekmez.", en: "Recognition runs on the device, with no internet or server." }
    shot: 1
featured: true
order: 30
---

PerSayar, Okey ıstakanızdaki taşları tek bir fotoğraftan tanır. Istakayı kamerayla çekin ya da galeriden seçin; uygulama perlerinizi ve çiftlerinizi bulur, elinizi açıp açamayacağınızı gösterir.

Tanıma telefonunuzda yapılır; sunucu ve internet bağlantısı gerekmez.
