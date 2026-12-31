```markdown
# Type-C Ustası

Kotlin ile yazılmış (`com.dayidevs.type_c_ustasi`), sade ve yerel 2D Android lehim & modül tamir oyunu. Doğru güç/soket modülünü yuvaya bırak, ısı penceresinde lehimle, silikonla ve onarımın tutup tutmadığını görmek için **TEST** adımını çalıştır.

## Oynanış Döngüsü

1. **Modül Yerleştir:** Alt tepsiden bir modülü sürükleyip boş yuvaya bırak (yerleştirmeden önce ipucu/önizleme yoktur).
2. **Lehimle:** Aşırı ısınmadan yeşil sıcaklık penceresi içinde merkez dairesel istasyonu basılı tut.
3. **Silikonla:** Lehim sonrası bağlantıyı sabitlemek için istasyona dokun.
4. **TEST:** Onarımı doğrulamak için istasyona dokun. Yanlış modül seçimleri bırakıldığı anda elenmez; **TEST** sırasında ekran sarsıntısı, parçacık ve titreşimle başarısız olur.

## Temel Özellikler

- **50 Cihazlık Katalog:** `SOCKET_TYPE_C`, `TP4056_5V` ve `PD_65W` olarak eşleştirilmiş soketler, powerbank'ler, modemler, termal yazıcılar, PC/gömülü kartlar ve yüksek akımlı cihazlar.
- **Karıştırılmış Sıra:** Yeniden karıştırmalarda tekrarı azaltan rastgele cihaz akışı.
- **Level & Havya Ölçekleme:** `SharedPreferences` ile kalıcı kayıt (`best`, `counter`, `total_repaired`, `level`, `score`), `45W`–`120W` arası havya gücü, artan lehim penceresi ve seviye yükseldikçe azalan ısıl dalgalanma.
- **Yalın Arayüz & Titreşim:** Üst HUD çubuğu, programatik yedekli `res/drawable` bitmap desteği, `VibrationEffect` titreşimi; reklam ve ses dosyası yok.

## Proje Yapısı

- `app/src/main/java/com/dayidevs/type_c_ustasi/MainActivity.kt` — Tek dosyalık oyun döngüsü, katalog, canvas çizimi ve dokunmatik giriş.
- `app/src/main/res/drawable/` — İsteğe bağlı `mod_tp4056_5v`, `mod_pd_65w` ve `mod_socket_typec` görselleri.
- `app/src/main/res/mipmap-anydpi-v26/` — Adaptive başlatıcı simge yapılandırması (`ic_launcher`, `ic_launcher_round`).
- `docs/` — İsteğe bağlı GitHub Pages dosyaları (`index.html`, ekran görüntüleri).

## Derleme ve Kurulum

1. Projeyi Android Studio'da aç ve `applicationId` / paket adının `com.dayidevs.type_c_ustasi` olduğunu doğrula.
2. **Build > Build Bundle(s) / APK(s) > Build APK(s)** (debug) veya **Build > Generate Signed Bundle / APK** (release) ile APK üret.
3. Cihaza kur:

```bash
adb install app/build/outputs/apk/debug/app-debug.apk

```

## İndirme (GitHub Releases) ve Pages

* **APK İndir:** En güncel derleme için [GitHub Releases](https://www.google.com/search?q=https://github.com/dayidevs/type-c-ustasi/releases/latest) sayfasındaki APK dosyasını kullan (GitHub Pages statik web dosyaları barındırır; APK'lar doğrudan tarayıcıda çalışmaz).
* `local.properties`, `.gradle/`, `build/` ve imza anahtarlarını (`.jks` / `.keystore`) Git'e ekleme.

```

```
