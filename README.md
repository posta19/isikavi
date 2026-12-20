# Işık Avı / Light Hunt

**Türkçe** · [English](#english)

## Türkçe

Işık Avı, telefon kamerasıyla oynanan bir saklambaç oyunu. Saklananlar önce kendilerini kaydeder, arayan telefonla odayı tarar. Kayıtlı bir yüzü 1 saniye kadrajda tutarsan o oyuncu elenir. Oyun Türkçedir.

### Nasıl oynanır

1. Oyunu telefonun tarayıcısında (Chrome ya da Safari) `https` adresinden aç ve **Oyun kur**'a bas. Kamera iznini ver. Yüz tanıma modelleri ilk açılışta indirilir.
2. **Kayıt:** Saklananlar sırayla yüzünü kadraja alıp **Katıl**'a basar (isim isteğe bağlı). Telefonu tutan arayan kaydolmaz. En az 2, en fazla 8 oyuncu.
3. **Oyunu başlat:** Saklanma süresi başlar. Saklananlar saklanır, arayan gözlerini kapalı tutar. Ekranda geri sayım görünür, son 5 saniyede sesli uyarı gelir.
4. **Arama modu açıldı:** Kamera devreye girer. Kayıtlı bir oyuncunun yüzü kadrajda 1 saniye kalırsa yakalanır. Oyuncunun adı ekranda belirir, listede üstü çizilir ve ses çalar.
5. Tüm oyuncular yakalanırsa **Işık kazanır**. Süre dolarsa **Gölge kazanır**.

### Puanlama

- Her yakalama 100 puandır. Uzaktaki yüz için ek puan verilir.
- 20 saniye içinde art arda yakalamalar kombo çarpanı kazandırır (en fazla x5).

### Ses ve duyurular

- Ses efektleri (katılma, geri sayım, arama modu, kilitlenme, yakalama, bitiş) ve sesli anonslar vardır. Ayarlardan ayrı ayrı kapatılabilir, oyun sırasında **Ses** düğmesiyle toplu kapatılır.
- "Arama modu açıldı", "… yakalandı", "Son 30 saniye" gibi duyurular ekranda yazı olarak da çıkar.

### Karanlık modu

Ayarlardan açılırsa yüz yalnızca yeterli ışık varsa yakalanır. Feneri ve ışığı kendin yönetirsin. Fener düğmesi yalnızca destekleyen telefonlarda (çoğu Android) görünür.

### Gizlilik ve güvenlik

- Bu oyun **yüz tanıma** kullanır. Yüz verisi hassas kişisel veridir.
- Her oyuncu kendi isteğiyle kaydolur. Kayıtsız kişiler yakalanmaz.
- Kayıt sırasında yüzün sayısal bir imzası ve küçük bir avatar çıkarılır. Bunlar yalnızca bu telefonun belleğinde tutulur. Diske yazılmaz, hiçbir yere gönderilmez.
- Veriler **Yeni oyun (verileri sil)** düğmesine basınca ya da sayfa kapanınca silinir. **Aynı oyuncularla tekrar** seçeneği verileri oyun bitene kadar tutmaya devam eder.
- Modeller ve kütüphane internetten indirilir, kamera görüntüsü ise cihazdan çıkmaz.
- Oyuncular önceden kabul etmeli. Karanlıkta güvenli bir alanda oyna, koşma.

### Sınırlar

- Yüz tanıma kusursuz değildir. Birbirine benzeyen kişileri, kötü ışığı ya da maskeyi karıştırabilir.
- Kayıtlı bir kişinin fotoğrafı ya da ekrandaki yüzü de tanınır.
- Telefon tek bir arayanın elindedir. Telefonlar arasında bağlantı yoktur.

### Gereksinimler

- Kamerası olan bir telefon ya da bilgisayar
- `https` adresi (kamera `file://` ile açılan sayfalarda ve çoğu HTML editörü önizlemesinde çalışmaz)
- Güncel Chrome ya da Safari, internet bağlantısı (ilk açılışta yaklaşık 10 MB)

### Teknik notlar

- Tek dosya: `isik-avi.html`. Derleme gerekmez.
- Yüz algılama ve tanıma için [@vladmandic/face-api](https://www.npmjs.com/package/@vladmandic/face-api) kullanılır (Tiny Face Detector, 68 nokta yüz işareti, yüz tanıma ağı).
- Oyuncu eşleştirme, 128 değerli yüz imzaları arasındaki mesafeye bakar.

---

## English

Light Hunt is a hide-and-seek game played with your phone camera. Hiders register first, then the seeker scans the room. Keep a registered face in frame for 1 second and that player is out. The game interface is in Turkish.

### How to play

1. Open the game over `https` in your phone browser (Chrome or Safari) and tap **Oyun kur** (Set up game). Allow camera access. The face recognition models are downloaded on first launch.
2. **Registration:** Hiders take turns putting their face in frame and tapping **Katıl** (Join). A name is optional. The seeker holding the phone does not register. 2 to 8 players.
3. **Start the game:** The hiding countdown begins. Hiders hide while the seeker keeps their eyes closed. A countdown shows on screen with beeps in the last 5 seconds.
4. **Search mode on:** The camera turns on. If a registered player's face stays in frame for 1 second, they are caught. Their name appears on screen, is struck out in the list, and a sound plays.
5. If everyone is caught, **Light wins**. If time runs out, **Shadow wins**.

### Scoring

- Every catch is worth 100 points, with a bonus for faces farther away.
- Catches within 20 seconds of each other build a combo multiplier (up to x5).

### Sound and announcements

- Sound effects (joining, countdown, search mode, lock-on, catch, game end) and voice announcements are included. Each can be turned off in settings, and the **Ses** (Sound) button mutes everything during play.
- Announcements such as "Arama modu açıldı" (Search mode on), "… yakalandı" (… caught) and "Son 30 saniye" (Last 30 seconds) also appear as on-screen text.

### Dark mode

When enabled in settings, a face is caught only if there is enough light on it. You manage the torch and the lighting yourself. The torch button appears only on supported phones (most Android devices).

### Privacy and safety

- This game uses **face recognition**. Face data is sensitive personal data.
- Each player registers voluntarily. Unregistered people are never caught.
- Registration creates a numeric face signature and a small avatar. They are kept only in this phone's memory. They are not written to disk and never sent anywhere.
- The data is deleted when you press **Yeni oyun (verileri sil)** (New game, delete data) or close the page. **Aynı oyuncularla tekrar** (Replay with the same players) keeps the data for the next round.
- The libraries and models are downloaded from the internet, but camera video never leaves the device.
- All players should agree beforehand. Play in a safe area when it is dark, and do not run.

### Limitations

- Face recognition is not perfect. It can confuse look-alikes, poor lighting or masks.
- A photo of a registered person, or a face on a screen, is also recognized.
- One seeker holds the phone. Phones are not connected to each other.

### Requirements

- A phone or computer with a camera
- An `https` address (the camera does not work on `file://` pages or in most HTML editor previews)
- A current version of Chrome or Safari and an internet connection (about 10 MB on first launch)

### Technical notes

- Single file: `isik-avi.html`. No build step.
- Face detection and recognition use [@vladmandic/face-api](https://www.npmjs.com/package/@vladmandic/face-api) (Tiny Face Detector, 68-point landmarks, face recognition net).
- Player matching compares the distance between 128-value face signatures.

---

## Aile sürümü / Family version (`isik-avi-ag.html`)

**TR:** 8 kişiye kadar, sunucusuz, telefonlar arası bağlantılı sürüm. Herkes kendi telefonunda takımını (Işık = arayan, Gölge = saklanan) seçer ve kendi yüzünü kaydeder. 1. turda Işık arar, 2. turda roller değişir. Yakalanma süreleri ekranın köşesinde görünür. Telefonlar aynı Wi-Fi'de QR kod ya da kod yapıştırarak bağlanır (Bluetooth web sayfalarında mümkün değil). Yüz verisi yalnızca odadaki telefonların belleğinde tutulur, hiçbir yere yüklenmez. Yüzünü koluyla kapatan kişi algılanmaz, yani yakalanamaz. Bu bir ev kuralı olarak belirlenmeli.

Adres: `https://posta19.github.io/isikavi/isik-avi-ag.html`

**EN:** Serverless networked version for up to 8 players. Each player picks a team (Light = seekers, Shadow = hiders) and registers their own face on their own phone. Round 1 Light seeks, round 2 swaps. Catch times show in a screen corner. Phones pair on the same Wi-Fi through a QR code or pasted code (no Bluetooth from web pages). Face data stays in the memory of the phones in the room and is never uploaded. A covered face is not detected, so it cannot be caught; treat it as a house rule.

### Nesne Avı (aile sürümünde) / Object Hunt

**TR:** Ev sahibi lobide "Nesne avı başlat"a basar. Ekranda rastgele bir sembol çıkar (çiçek, bardak, araba, otobüs, televizyon…). Kamera gerçeğini, oyuncağını ya da resmini görünce puan verir. Ne kadar çabuk bulunursa puan o kadar yüksek (20–100, ilk bulana +25). Ödül sesi, konfeti ve sesli övgü vardır. Kayıt gerekmez. Tek telefonla da oynanır. Çiçek için saksıdaki bitki ya da vazodaki çiçek algılanır. Model (yaklaşık 5 MB) ilk açılışta iner.

Bağlantı: QR okunmazsa "Linki paylaş" ile WhatsApp/SMS'ten link gönderilir, linke basmak yeter. Cevap kodu da "Kodu paylaş" ile gönderilir, ev sahibi "Yapıştır"a basar.

**EN:** The host starts "Nesne avı" from the lobby. A random symbol appears; the camera scores when it sees the real thing, a toy or a picture. Faster means more points (20-100, +25 for the first finder), with reward sounds and confetti. No face registration needed; works solo. Pairing falls back to a shared link (WhatsApp/SMS) when QR scanning fails.

### Av ve avcı: bonus hedefleri / Prey and hunter bonus targets

**TR:** Saklambaç artık 10 dakikalık tur olabilir. Her 45 saniyede bir ortak hedef çıkar (çiçek, bardak, araba…). Av hedefi kameraya gösterirse hayatta kalma süresine tur süresinin yarısı kadar bonus (10 dk turda +5 dk) eklenir, ama tüm avlara "Avcı sesi duydu, sessiz ol!" uyarısı gider, avcılara "SES DUYULDU" bildirimi düşer. Avcı hedefi bulursa avcı takımı aynı bonusu alır. Her oyuncu her hedeften bir kez bonus alır. Puan: av = hayatta kalma süresi + bonus, avcı = yakalama kazancı + bonus.

**EN:** Rounds can be 10 minutes. Every 45 s a shared target appears. A hider who shows it to the camera gets half the round length as bonus survival time, but all hiders get a "Hunter heard a sound, be quiet!" warning and hunters get a "SOUND HEARD" alert. Hunters who find it earn the same bonus for their team.
