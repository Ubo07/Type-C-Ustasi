# Type-C Ustası

Kotlin ile yazılmış (`com.dayidevs.type_c_ustasi`), sade ve yerel 2D Android lehim & modül tamir oyunu. Doğru güç/soket modülünü yuvaya bırak, ısı penceresinde lehimle, silikonla ve onarımın tutup tutmadığını görmek için **TEST** adımını çalıştır.

## İndir (GitHub Releases)

- En güncel APK dosyası **Releases** sekmesindedir: [Type-C Ustası Releases](https://github.com/dayidevs/type-c-ustasi/releases/latest)
- APK'yı telefona indirip kurulum sırasında istenirse **Bilinmeyen kaynaklardan yükle** iznini vererek kurabilirsin.

## Oynanış Döngüsü

1. **Modül Yerleştir:** Alt tepsiden bir modülü sürükleyip boş yuvaya bırak (yerleştirmeden önce ipucu/önizleme yoktur).
2. **Lehimle:** Aşırı ısınmadan yeşil sıcaklık penceresi içinde merkez dairesel istasyonu basılı tut.
3. **Silikonla:** Lehim sonrası bağlantıyı sabitlemek için istasyona dokun.
4. **TEST:** Onarımı doğrulamak için istasyona dokun. Yanlış modül seçimleri bırakıldığı anda elenmez; **TEST** sırasında ekran sarsıntısı, parçacık ve titreşimle başarısız olur.

## Temel Özellikler

- **50 Cihazlık Katalog:** `SOCKET_TYPE_C`, `TP4056_5V` ve `PD_65W` olarak eşleştirilmiş soketler, powerbank'ler, modemler, termal yazıcılar, PC/gömülü kartlar ve yüksek akımlı cihazlar.
- **Karıştırılmış Sıra:** Yeniden karıştırmalarda tekrarı azaltan rastgele cihaz akışı.
- **Level & Havya Ölçekleme:** `SharedPreferences` ile kalıcı kayıt (`best`, `counter`, `total_repaired`, `level`, `score`), `45W`–`120W` arası havya gücü, artan lehim penceresi ve seviye yükseldikçe azalan ısıl dalgalanma.
- **Yalın Arayüz & Titreşim:** Üst HUD çubuğu, `VibrationEffect` titreşimi; reklam ve ses dosyası yok.

## Lisans / Not

Bu proje kapalı kaynak dağıtım içindir; kaynak kodun izinsiz kopyalanması, değiştirilmesi veya yeniden dağıtılması yasaktır.

İsteyen olursa projenin kodlarını verebilirim😊
