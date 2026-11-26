<img src="docs/hero.png" alt="Vitality Connect: social fitness and health tracking. Left: the title and three facts, 4 tabs, 20 foods and Expo SDK 54. Right: two real screens from the demo video, the home screen with the daily water tracker and the Events screen with a featured trekking event." width="100%">

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#known-limits">Known limits</a> ·
  <a href="#türkçe">Türkçe</a>
</p>

**Vitality Connect** is a mobile app that mixes health tracking with a social side. You log water and food, calculate your daily calorie needs, join group events and compete with other people in challenges. The interface is in English, with Turkish food names in the calorie list.

It was built with prompts on Orchids, an AI app builder, as a week 2 assignment for Mobile App Development.

**Built with:** Expo SDK 54 · React Native · Expo Router · NativeWind · Zustand.

## Demo

<p align="center"><img src="docs/screens.png" alt="Fig. 1: six real screens from the demo video. Home with the water tracker, Events, the 1v1 duel comparison, the global leaderboard, the calorie list and the BMR calculator." width="100%"></p>

<p align="center"><sub><b>Fig. 1</b> · Six screens taken from the demo video in this repo, <a href="uygulama_tanıtım_videosu.mp4"><code>uygulama_tanıtım_videosu.mp4</code></a> (2 min 42 s).</sub></p>

## What it does

<table>
  <tr><td><b>Home</b></td><td>Daily water tracker with a 3400 ml goal and +200, +350 and +500 ml buttons, plus exercise categories such as office and accessible sports.</td></tr>
  <tr><td><b>Discover</b></td><td>Five group events, such as trekking in Belgrad Forest or a Bosphorus morning run, with filters and join or leave buttons.</td></tr>
  <tr><td><b>Challenges</b></td><td>Active challenges with progress bars, a global leaderboard and a 1v1 duel that compares time, pace, speed, calories and elevation.</td></tr>
  <tr><td><b>Calorie list</b></td><td>20 foods with calories per 100 g, grouped as breakfast, fruit, protein and carbs. Tapping a food adds it to today's log.</td></tr>
  <tr><td><b>BMR calculator</b></td><td>Mifflin-St Jeor formula for men and women, multiplied by one of five activity levels (1.2 to 1.9) to get daily needs (TDEE).</td></tr>
  <tr><td><b>Profile</b></td><td>Stats, goal rings and achievements, with links to the calorie list and the calculator.</td></tr>
</table>

## How it works

The app lives in `frontend/`. Expo Router turns the files in `frontend/app/` into screens: four tabs in `app/(tabs)/` and three stack screens, `duel`, `calorie-index` and `bmr-calculator`. A small Zustand store in `frontend/store/appStore.ts` keeps the water total, the food log and joined events and challenges while the app is open.

`backend/` holds a [Hono](https://hono.dev) server that only answers "Hello Hono!". All app data is written into the screens.

## Run it

You need Node.js and the Expo Go app on your phone.

```bash
git clone https://github.com/huseyinbaranisik/mobile_dev_week_2_Vitality_Connect.git
cd mobile_dev_week_2_Vitality_Connect/frontend
npm install
npx expo start
```

Scan the QR code in the terminal with Expo Go. Press `w` to open it in a browser instead.

## Known limits

- The Orchids preview link from the assignment no longer works. The demo video in the repo is the reliable way to see the app.
- Events, people, leaderboards and duel results are sample data written into the code.
- Nothing is saved. The water total, food log and joined events reset when the app restarts.
- The header avatars load from pravatar.cc and the exercise photos from Unsplash, so those images need an internet connection.

---

## Türkçe

**Vitality Connect**, sağlık takibini sosyal bir tarafla birleştiren bir mobil uygulama. Su ve yemek kaydı tutarsın, günlük kalori ihtiyacını hesaplarsın, grup etkinliklerine katılır ve meydan okumalarda başkalarıyla yarışırsın. Arayüz İngilizce, kalori listesindeki yemeklerin Türkçe adları da var.

Mobil Uygulama Geliştirme dersinin 2. hafta ödevi olarak, bir yapay zekâ uygulama oluşturucusu olan Orchids üzerinde istemlerle yapıldı.

**Teknoloji:** Expo SDK 54 · React Native · Expo Router · NativeWind · Zustand.

### Demo

Şekil 1'deki altı ekran, repodaki [`uygulama_tanıtım_videosu.mp4`](uygulama_tanıtım_videosu.mp4) demo videosundan (2 dk 42 sn) alındı.

### Neler yapıyor

- **Ana sayfa:** 3400 ml hedefli su takibi, +200, +350 ve +500 ml butonları; ofis ve engelli sporları gibi egzersiz kategorileri.
- **Keşfet:** Belgrad Ormanı yürüyüşü ya da Boğaz'da sabah koşusu gibi beş grup etkinliği; filtre, katıl ve ayrıl butonları.
- **Meydan okumalar:** İlerleme çubuklu aktif görevler, küresel liderlik tablosu ve süre, tempo, hız, kalori ve irtifayı karşılaştıran 1'e 1 düello.
- **Kalori cetveli:** Kahvaltı, meyve, protein ve karbonhidrat gruplarında, 100 g başına kalorisiyle 20 yemek. Dokununca günlük kayda eklenir.
- **BMR hesaplayıcı:** Kadın ve erkek için Mifflin-St Jeor formülü; beş aktivite seviyesinden biriyle (1,2–1,9) çarpılarak günlük ihtiyaç (TDEE) bulunur.
- **Profil:** İstatistikler, hedef halkaları ve başarımlar; kalori cetveline ve hesaplayıcıya bağlantılar.

### Nasıl çalışıyor

Uygulama `frontend/` klasöründe. Expo Router, `frontend/app/` içindeki dosyaları ekrana çevirir: `app/(tabs)/` altında dört sekme ve `duel`, `calorie-index`, `bmr-calculator` ekranları. `frontend/store/appStore.ts` içindeki küçük Zustand deposu, uygulama açıkken su toplamını, yemek kaydını ve katılınan etkinlikleri tutar. `backend/` klasöründeki [Hono](https://hono.dev) sunucusu yalnızca "Hello Hono!" döner; tüm veriler ekranların içinde yazılı.

### Çalıştır

Node.js ve telefonda Expo Go uygulaması gerekir.

```bash
git clone https://github.com/huseyinbaranisik/mobile_dev_week_2_Vitality_Connect.git
cd mobile_dev_week_2_Vitality_Connect/frontend
npm install
npx expo start
```

Terminaldeki QR kodu Expo Go ile tara. Tarayıcıda açmak için `w` tuşuna bas.

### Bilinen sınırlar

- Ödevdeki Orchids önizleme bağlantısı artık çalışmıyor. Uygulamayı görmenin güvenilir yolu repodaki demo videosu.
- Etkinlikler, kişiler, liderlik tablosu ve düello sonuçları koda yazılmış örnek veriler.
- Hiçbir şey kaydedilmez. Su toplamı, yemek kaydı ve katılınan etkinlikler uygulama yeniden açılınca sıfırlanır.
- Profil fotoğrafları pravatar.cc'den, egzersiz fotoğrafları Unsplash'ten yüklenir; bu görseller için internet gerekir.
