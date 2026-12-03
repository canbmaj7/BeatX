# BeatX

**Sarix Studio** · Tarzını seç, davul hazır. Davul programlamayı bilmene gerek yok.

> Deneme sürümü: geri bildirimlerinle gelişiyor.

## Ne yapar?

DAW'da bir enstrüman kanalına takılır ve seçtiğin tarzda hazır davul ritmi çalar. Sesler sample değil, BeatX içinde üretilir.

| Bölüm | Ne yapar |
|---|---|
| **Tarz** | Pop, Rock, Trap, Hip-hop, Reggaeton, Afro ve Türk ritimleri: Çiftetelli, Roman 9/8, Halay, Arabesk |
| **Doluluk** | Ritmi sadeden doluya götürür; her 4. ölçüde kendiliğinden geçiş (dolgu) çalar |
| **Sallantı** | Düz ritmi sallantılı (swing) yapar |
| **İnsan gibi** | Vuruşların zamanı ve gücü hafifçe oynar, makine gibi durmaz |
| **Bas / Orta / Tiz** | Bas davul, trampet ve hi-hat gruplarının sesini ayarlar |

Ritmi kendin de düzenleyebilirsin: kareye tıkla, vuruş eklensin ya da silinsin; davul adına tıkla, o ses sussun. **Öneriye dön** ile ilk hâline döner.

DAW çalınca BeatX onun temposuna uyar. **MIDI'yi sürükle** ile 4 ölçülük ritmi DAW'ına MIDI olarak bırakabilirsin.

## İndir

**[Releases](../../releases)** sayfasındaki en yeni sürüm (şimdilik deneme sürümü).

| Sistem | Dosya |
|---|---|
| macOS (Apple Silicon + Intel) | `BeatX-macos.pkg`: çift tıkla, kur |
| Windows 10/11 (64-bit) | `BeatX-windows.exe`: çift tıkla, kur |
| Linux | `BeatX-linux.zip`: aç, `install.sh` çalıştır |

Kurulumla iki şey gelir: DAW'da kullanılan **plugin** ve DAW'sız açılan **BeatX uygulaması**.

**Bir kez kurman yeter.** Yeni sürüm çıkınca BeatX'in üstünde **Güncelle** düğmesi görünür; basınca yeni sürüm iner ve kurulur.

## macOS

1. `BeatX-macos.pkg` dosyasına çift tıkla.
2. "Doğrulanamayan geliştirici" uyarısı çıkarsa: **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**, sonra dosyayı tekrar aç.
3. Devam → Yükle (Mac şifren istenir).
4. Plugin AU ve VST3 olarak kurulur (VST3: `/Library/Audio/Plug-Ins/VST3/Sarix Studio`). Uygulama: **Uygulamalar → Sarix Studio → BeatX**.

## Windows

1. `BeatX-windows.exe` dosyasına çift tıkla.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
3. Kur. Plugin `C:\Program Files\Common Files\VST3\Sarix Studio` klasörüne gider. Uygulama: **Başlat menüsü → Sarix Studio → BeatX**.

## Linux

Zip'i aç, klasörde `./install.sh` çalıştır. VST3 `~/.vst3/Sarix Studio`, LV2 `~/.lv2` içine kurulur (sudo gerekmez).

## DAW'da açma

Bütün Sarix uygulamaları bilgisayarında ve DAW'ın plugin listesinde **Sarix Studio** adı altında toplanır.


Plugin listesini yeniden tara. FL Studio: **Options → Manage plugins → Find plugins**. Logic: açılışta kendisi tarar. Reaper: **Preferences → Plug-ins → VST → Re-scan**. BeatX, *Sarix Studio* altında **enstrüman** olarak görünür; yeni bir enstrüman kanalına ekle ve DAW'da çal'a bas.
