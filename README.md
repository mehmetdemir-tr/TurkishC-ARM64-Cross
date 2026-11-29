# TurkishC (ARM64 Cross Compile Edition)

TurkishC; C++, C# vb. C tabanlı programlama dillerine benzer tamamen Türkçe sözdiziminden (syntax) oluşan bir C dili varyasyonudur.

## Özellikleri:
* **%100 Türkçe sözdizimi**: Yabancı kelimeler en az seviyeye indirilmiştir.
* **Gömülü sözlük**: `turkishc.h` sayesinde ayrı bir başlık dosyasına ihtiyacınız olmaz.
* **Çoklu argüman desteği**: Programı derlerken yanına ek dosya girebilirsiniz.

## VS Code Kurulumu

1. `turkishc-0.1.0.vsix` dosyasını VS Code'a yükleyin:
   - **Extensions** (Eklentiler) sekmesine gidin
   - Üstteki `...` menüsünden **Install from VSIX...** seçin
   - `turkishc-0.1.0.vsix` dosyasını seçin
2. VS Code'u yeniden başlatın.
3. `.tc` veya `.turkc` uzantılı dosyaları açın — Türkçe sözdizimi vurgusu otomatik etkinleşir.

## Derleme

**Derleyiciyi derlemek için (PatiOS toolchain ile):**
```shell
gcc -x c turkishc.turkc -o turkishc
```

**Herhangi bir `.tc` / `.turkc` kodunu derlemek için:**
```shell
./turkishc test.turkc
./test
```

## NOT: Örnek kod için [test.turkc](test.turkc)'yi inceleyebilirsiniz.

## Lisans (License)
Bu proje **GNU GPL v3.0** ile lisanslanmıştır.

# Operatör listesi:
## 1. Kontrol ve Akış Yönetimi

| TurkishC Kelimesi | Orijinal C Karşılığı | İşlevi |
|---|---|---|
| ana_fonksiyon | main | Programın başlangıç noktası |
| eger | if | Koşul bloğu |
| yoksa else | else | Alternatif blok |
| degis | switch | Çoklu seçim |
| kalip | case | Seçenek |
| varsayilan | default | Varsayılan blok |
| icin | for | Döngü |
| sirada | while | Koşullu döngü |
| yap | do | En az bir kez çalışan döngü |
| kir | break | Döngü sonlandırıcı |
| devamet | continue | Sonraki adıma geç |
| don | return | Değer döndür |
| git | goto | Etiketlere atla |
| basla | { | Blok başlat |
| bitir | } | Blok bitir |

## 2. Hazır Temel Fonksiyonlar

| TurkishC Kelimesi | Orijinal C Karşılığı | İşlevi |
|---|---|---|
| yazdir | printf | Ekrana yazdır |
| dyazdirf / fyazdir | fprintf | Dosyaya yazdır |
| snyazdir | snprintf | Tampona güvenli yazdır |
| karakterkoy | putchar | Tek karakter bas |
| karakteral | getchar | Tek karakter oku |
| kaldir | remove | Dosya sil |

## 3. Veri Tipleri

| TurkishC | C | Açıklama |
|---|---|---|
| tamsayi | int | Tam sayı |
| karakter | char | Karakter |
| sayi | float | Ondalık |
| cifte | double | Hassas ondalık |
| bosluk | void | Değersizlik |
| kisa | short | Küçük tam sayı |
| uzun | long | Büyük tam sayı |
| imzali | signed | İşaretli |
| imzasiz unsigned | unsigned | İşaretsiz |
| mantiksal | _Bool | Mantıksal |
| karmasik | _Complex | Karmaşık sayı |
| sanal | _Imaginary | Sanal sayı |

## 4. Kullanıcı Tanımlı Tipler

| TurkishC | C | Açıklama |
|---|---|---|
| yapi | struct | Yapı |
| birlik | union | Birlik |
| secenek | enum | Sıralama |
| turtanimi | typedef | Takma isim |

## 5. Depolama ve Ömür Belirleyiciler

| TurkishC | C | Açıklama |
|---|---|---|
| oto | auto | Yerel |
| kaydet | register | Yazmac |
| statik | static | Kalıcı |
| dis | extern | Harici |

## 6. Tip Niteleyiciler

| TurkishC | C | Açıklama |
|---|---|---|
| sabit | const | Değişmez |
| degisken | volatile | Donanım verisi |
| kisitla | restrict | Bellek optimizasyonu |
| satirici | inline | İç yerleştirme |

## 7. Özel Operatörler

| TurkishC | C | Açıklama |
|---|---|---|
| buyukluk | sizeof | Bellek boyutu |
| BOS | NULL | Boş gösterici |
| dogru | 1 | Doğru |
| yanlis | 0 | Yanlış |
| hizala | _Alignas | Bellek hizalama |
| hizaboyutu | _Alignof | Hizalama boyutu |
| yerel_ip | _Thread_local | Thread özelu |
| statik_iddia | _Static_assert | Derleme doğrulama |
| donusyapma | _Noreturn | Geri dönmez |
| jenerik | _Generic | Aşırı yükleme |
