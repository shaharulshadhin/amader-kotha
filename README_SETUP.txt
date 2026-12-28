❤️ আমাদের কথা — Personal Couple App Setup
==========================================

Eta Shadhin ar Rojoni-r private romantic app. Onno karo jonno na.
Chat, photo, voice note, audio call, video call — sob ache.

EKHON KI OBOSTHA
----------------
Firebase link app-er vitore bosano ache (Shadhin-er Amader Kotha project).
Kintu database ekhon LOCKED ache — Rules Publish na korle message jabe na.
Niche STEP 2-er Rules obosshoi Publish korte hobe.

STEP 1: FIREBASE BANANO (free)
------------------------------
1. console.firebase.google.com e jao, Google account diye login.
2. "Create a project" / "Add project" > name daw: amader-kotha > Continue.
3. Google Analytics chaile OFF kore Create project.
4. Left menu: Build > Realtime Database > Create Database.
5. Location select kore Next > "Start in test mode" > Enable.
6. Upor-e ekta link dekhabe, emon:
   https://amader-kotha-xxxxx-default-rtdb.firebaseio.com
   ba https://amader-kotha-xxxxx-default-rtdb.asia-southeast1.firebasedatabase.app
   Ei link-tai amake (Muse-ke) pathiye daw — ami index.html-e bosiye dibo.
   Ba nije app-er setup screen-e "Firebase link" ghore paste koreo cholbe.

STEP 2: RULES BOSANO (nirapottar jonno, khub joruri)
----------------------------------------------------
Test mode 30 din por bondho hoye jay, ar pura database khola thake.
Tai:
1. Firebase > Realtime Database > Rules tab.
2. Ager lekha sob muche firebase-rules.json file-er lekha bosao.
3. Publish chap daw.
Ei rules-e pura database keu list kore porte parbe na.
Sudhu gopon code jana thaklei tomader room khulbe.
(App-er Settings thekeo "Firebase Rules copy" button-e rules paba.)

STEP 3: WEBSITE-E TOLA
----------------------
1. GitHub-e NOTUN private repo banaw (voter / SFBD / Hisab / School repo-te NA).
2. Ei file gula upload koro: index.html, manifest.json, sw.js, icon-192.png, icon-512.png
3. Cloudflare Pages-e sei repo connect koro. Ekta link paba.
4. Link-ta sudhu bou-ke daw. Public share koro na.

STEP 4: DUI PHONE-E SETUP
-------------------------
Shadhin-er phone: app kholo > "Shadhin" select > gopon code > Shuru.
Rojoni-r phone: app kholo > "Rojoni" select > EK-I gopon code > Shuru.
Gopon code dui phone-e hoboho ek hote hobe. Code kauke dio na.
Tarpor Settings (⋮) theke:
- "App Install" chap diye home screen-e app bosaw.
- "Notification chalu" chap diye permission daw.

KI KI ACHE
----------
- Instant chat, online / typing / seen (✓✓ nil)
- Photo pathano (auto compress, tai fast)
- Voice note (🎤 chap diye bolo, ⏹️ chap diye pathaw)
- Audio call + Video call (mute, camera off, camera ghorano)
- Dark mode, emoji, notification
- Nijer message-e double-tap korle muche fela jay

JANA DORKAR
-----------
- App puropuri bondho thakle WhatsApp-er moto call ring nao aste pare,
  notification ashbe. Call dhorar jonno app khola/background-e rakho.
- Qatar network-e video call majhe majhe block hote pare. WiFi-te best cholbe.
- Photo/voice Firebase-e save thake. Onek photo jomle free limit (1GB)
  sesh hote pare — majhe majhe purano photo muche dio.
