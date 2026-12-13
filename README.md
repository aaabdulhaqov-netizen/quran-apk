[README.md](https://github.com/user-attachments/files/36278285/README.md)
# Қуръон — тарҷумаи тоҷикӣ (барномаи Android)

Ин лоиҳа худаш файли APK месозад. Компютер ва Android Studio лозим нест.

## Роҳи 1: тавассути GitHub (ройгон)

1. Дар github.com ҳисоб кушоед ва репозиторийи нав созед (Public ё Private).
2. Ҳамаи файлҳои ин папкаро ба репозиторий бор кунед (Add file -> Upload files).
   Диққат: папкаи `.github/workflows/build-apk.yml` бояд бо ҳамин роҳ бошад.
   Агар аз телефон кор кунед ва папкаи `.github` бор нашавад: Add file -> Create new file,
   дар майдони ном `.github/workflows/build-apk.yml` нависед ва мундариҷаи файлро гузоред.
3. Ба ҷадвали Actions равед. Кори «Build APK» худаш оғоз мешавад (тақрибан 5-8 дақиқа).
   Агар оғоз нашуд, онро интихоб карда «Run workflow»-ро пахш кунед.
4. Вақте сабз шуд, кори анҷомёфтаро кушоед. Дар поён, дар қисми Artifacts,
   файли `quran-tj-apk` ҳаст. Онро боргирӣ кунед (ZIP аст), дарунаш `app-debug.apk`.
5. APK-ро ба телефон диҳед ва кушоед. Насб аз манбаъҳои номаълумро иҷозат диҳед.

## Роҳи 2: дар компютери худатон

Node.js 20 ва JDK 17 лозиманд, ва Android SDK (аз Android Studio).

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Баъд аз насб

Барнома кушода, «Офлайн» -> «Боргирии ҳамаи сураҳо»-ро пахш кунед (як бор, бо интернет).
Баъд ҳама чиз бе интернет кор мекунад.

Агар матнро тағйир додан хоҳед, файли `www/index.html`-ро иваз карда, дубора пуш кунед.
