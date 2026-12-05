<div align="center">

<img src="assets/icon.png" width="128" alt="Santteut icon">

# 산뜻 · Santteut

**Windows, light and fresh again.**
**윈도우를 다시 가볍고 상쾌하게.**
**Windows'unu yeniden hafif ve ferah yap.**

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-D4638C?logo=windows&logoColor=white)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20한국어%20%7C%20TR-B5EAD7)
![Portable](https://img.shields.io/badge/no%20install%20needed-E6E6FA)
![Open source](https://img.shields.io/badge/source-open-6CCBA5)
![No telemetry](https://img.shields.io/badge/telemetry-none-FFD1DC)

[**English**](#en) · [**한국어**](#ko) · [**Türkçe**](#tr)

</div>

<!-- Add a screenshot here: docs/screenshot.png -->

---

<a id="en"></a>
## 🇬🇧 English

> **산뜻** (*santteut*) is a Korean word for something fresh, light and neat. That is exactly how your PC should feel.

A cute, no-setup-headaches tool that turns off unneeded Windows services, telemetry, ads, built-in apps and AI features.

### ✨ Features

- 🎀 **Friendly pastel interface**: every item is a card with its own switch. Nothing is hidden.
- 🔍 **Shows the current state**: items that are already optimized are marked and left alone.
- 🪟 **Windows 10 / 11 aware**: AI and Widgets options appear only on Windows 11; Windows 10 gets its own "News and interests" option.
- 🌏 **Automatic language**: Korean, Turkish or English, picked from your system language (English for everything else).
- 🛟 **Safety first**: offers to create a System Restore point before changing anything. Risky items are unchecked by default.
- 📦 **Two ways to use it**: a one-file portable `.exe` or a classic installer.

### 📥 Download

Get the latest files from the [**Releases**](../../releases) page:

| File | What it is |
|---|---|
| `Santteut-Setup.exe` | Installer. Adds a Start menu entry, a desktop shortcut and an entry in *Apps & features*. |
| `Santteut.exe` | Portable. Just double-click, nothing is installed. |

Both ask for administrator permission, because changing services and system settings requires it.

### 🧭 How to use

1. Run **Santteut**.
2. Tick what you want to turn off. Open **Details** on a card to see every item inside it.
3. Keep **"Create a restore point first"** on, then press **Apply**.
4. Restart when it finishes.

### 🧹 What it can turn off

| Section | Examples |
|---|---|
| ❀ Unneeded services | Fax, Maps, Retail Demo, Media sharing, Parental controls, Insider service, SysMain*, Error reporting* |
| ♡ Privacy & telemetry | Diagnostics tracking, telemetry level, advertising ID, activity history, telemetry tasks |
| ☀ Performance & gaming | Delivery Optimization, startup delay, Game DVR, Edge background activity, OneDrive auto-start |
| ✿ Look & interface | Start menu ads and suggestions, Bing search in Start, Widgets (Win 11), News and interests (Win 10) |
| ❖ Built-in apps | News, Solitaire, Teams, Clipchamp, Cortana, Skype and more |
| ✦ AI (Windows 11 only) | Copilot, Recall, Click to Do, Copilot button |

\* *Not selected by default. They can be useful on some PCs (for example SysMain on hard drives).*

### 🛡️ Safety notes

- **Restore point:** if something does not feel right, use *System Restore*. Services can also be switched back on in `services.msc`.
- **No surprises:** removed built-in apps can be reinstalled from the Microsoft Store. OneDrive is only stopped from starting automatically; it is not uninstalled.
- **SmartScreen / antivirus warning:** the files are not code-signed, and tools that change system settings often trigger a warning. The full source code is in this repository, so you can read it and build it yourself.

### 🔒 Is it safe? Transparency

No tool can honestly promise "virus-free" on your behalf, so here is everything you need to check it yourself:

- **Open source:** all the code (`Santteut.cs`, `engine.ps1`, `installer/Setup.cs`) is in this repository. Read it before you run it.
- **No telemetry, no tracking:** the app does not collect or send any data, and it has no network code. (Removing the Widgets component calls Windows' own `winget` tool.)
- **Only built-in Windows tools:** PowerShell, `reg.exe` and `sc.exe`. In rare cases, to write a protected policy key, it creates a temporary scheduled task that runs as SYSTEM and deletes it right away. Behavior like this is also why antivirus programs may warn about it.
- **Built from the source you see:** release files are built by GitHub Actions from this repository. You can also build them yourself (see below).
- **Verify your download:** compare the hash with `SHA256SUMS.txt` on the release page:
  ```bat
  certutil -hashfile Santteut-Setup.exe SHA256
  ```
- **Scan it yourself:** upload the file to [VirusTotal](https://www.virustotal.com). Because the files are not code-signed, a few engines may show a false positive. If you are unsure, do not run it; build it from source instead.

### 🔨 Build it yourself

Nothing to install: Windows already includes the compiler.

```bat
build.bat              :: creates dist\Santteut.exe
build-installer.bat    :: creates dist\Santteut-Setup.exe (builds the exe first)
```

Pushing a tag such as `v1.0` also makes GitHub Actions build both files and attach them to the release.

### 🗑️ Uninstall

*Settings → Apps → Installed apps → Santteut → Uninstall* (installer version), or just delete `Santteut.exe` (portable version).

[↑ Back to top](#top)

---

<a id="ko"></a>
## 🇰🇷 한국어

> **산뜻**은 "상쾌하고 가볍고 말끔하다"는 뜻의 우리말입니다. 여러분의 PC도 그렇게 느껴져야 하니까요.

불필요한 윈도우 서비스, 원격 분석, 광고, 기본 앱, AI 기능을 끄는 귀엽고 간편한 도구입니다.

### ✨ 특징

- 🎀 **파스텔톤의 친근한 화면**: 모든 항목이 카드와 스위치로 표시됩니다. 숨겨진 것은 없습니다.
- 🔍 **현재 상태 표시**: 이미 최적화된 항목은 표시되고 다시 건드리지 않습니다.
- 🪟 **Windows 10 / 11 자동 구분**: AI와 위젯 항목은 Windows 11에만 나타나고, Windows 10에는 "뉴스 및 관심사" 항목이 나타납니다.
- 🌏 **자동 언어 감지**: 시스템 언어에 따라 한국어, 터키어, 영어로 표시됩니다 (그 외 언어는 영어).
- 🛟 **안전 우선**: 변경 전에 시스템 복원 지점을 만들 수 있습니다. 위험할 수 있는 항목은 기본적으로 선택되지 않습니다.
- 📦 **두 가지 사용 방법**: 파일 하나로 실행하는 포터블 `.exe` 또는 일반 설치 프로그램.

### 📥 다운로드

[**Releases**](../../releases) 페이지에서 최신 파일을 받으세요.

| 파일 | 설명 |
|---|---|
| `Santteut-Setup.exe` | 설치 프로그램. 시작 메뉴, 바탕 화면 바로 가기, "앱 및 기능" 항목이 추가됩니다. |
| `Santteut.exe` | 포터블. 더블클릭만 하면 되며 아무것도 설치되지 않습니다. |

서비스와 시스템 설정을 바꾸려면 관리자 권한이 필요하므로, 두 파일 모두 관리자 권한을 요청합니다.

### 🧭 사용 방법

1. **산뜻**을 실행합니다.
2. 끄고 싶은 항목을 선택합니다. 카드의 **자세히**를 열면 안에 있는 모든 항목을 볼 수 있습니다.
3. **"먼저 복원 지점 만들기"** 를 켠 채로 **적용**을 누릅니다.
4. 완료되면 PC를 다시 시작합니다.

### 🧹 끌 수 있는 항목

| 구역 | 예시 |
|---|---|
| ❀ 불필요한 서비스 | 팩스, 지도, 매장 데모, 미디어 공유, 자녀 보호, Insider 서비스, SysMain*, 오류 보고* |
| ♡ 개인정보 & 원격 분석 | 진단 추적, 원격 분석 수준, 광고 ID, 활동 기록, 원격 분석 작업 |
| ☀ 성능 & 게임 | 전송 최적화, 시작 지연, Game DVR, Edge 백그라운드 실행, OneDrive 자동 시작 |
| ✿ 화면 & 인터페이스 | 시작 메뉴 광고 및 추천, 시작 메뉴 Bing 검색, 위젯 (Win 11), 뉴스 및 관심사 (Win 10) |
| ❖ 기본 앱 | 뉴스, 솔리테어, Teams, Clipchamp, Cortana, Skype 등 |
| ✦ AI (Windows 11 전용) | Copilot, Recall, Click to Do, Copilot 버튼 |

\* *기본적으로 선택되지 않습니다. 일부 PC에서는 유용할 수 있습니다 (예: HDD의 SysMain).*

### 🛡️ 안전 안내

- **복원 지점**: 문제가 생기면 *시스템 복원*을 사용하세요. 서비스는 `services.msc`에서 다시 켤 수도 있습니다.
- **갑작스러운 삭제 없음**: 제거된 기본 앱은 Microsoft Store에서 다시 설치할 수 있습니다. OneDrive는 자동 시작만 꺼지며 삭제되지 않습니다.
- **SmartScreen / 백신 경고**: 파일에 코드 서명이 없고, 시스템 설정을 바꾸는 도구는 경고가 자주 뜹니다. 전체 소스 코드가 이 저장소에 공개되어 있으니 직접 읽고 빌드할 수 있습니다.

### 🔒 안전한가요? 투명성

어떤 도구도 "바이러스가 없다"고 대신 보증할 수는 없습니다. 그래서 직접 확인하실 수 있는 모든 방법을 알려드립니다.

- **오픈 소스**: 모든 코드(`Santteut.cs`, `engine.ps1`, `installer/Setup.cs`)가 이 저장소에 공개되어 있습니다. 실행하기 전에 읽어 보세요.
- **원격 분석·추적 없음**: 어떤 데이터도 수집하거나 전송하지 않으며, 네트워크 코드도 없습니다. (위젯 구성 요소 제거 시 Windows 자체의 `winget` 도구를 호출합니다.)
- **Windows 기본 도구만 사용**: PowerShell, `reg.exe`, `sc.exe`. 드물게 보호된 정책 키를 쓰기 위해 SYSTEM 권한의 임시 예약 작업을 만들었다가 바로 삭제합니다. 이런 동작 때문에 백신이 경고할 수 있습니다.
- **공개된 소스로 빌드**: 릴리스 파일은 이 저장소의 소스로 GitHub Actions가 빌드합니다. 직접 빌드할 수도 있습니다 (아래 참고).
- **다운로드 확인**: 릴리스 페이지의 `SHA256SUMS.txt`와 해시를 비교하세요.
  ```bat
  certutil -hashfile Santteut-Setup.exe SHA256
  ```
- **직접 검사**: [VirusTotal](https://www.virustotal.com)에 파일을 올려 보세요. 코드 서명이 없어서 일부 엔진에서 오탐이 나올 수 있습니다. 확신이 서지 않으면 실행하지 말고 소스에서 직접 빌드하세요.

### 🔨 직접 빌드하기

설치할 것이 없습니다. Windows에 컴파일러가 이미 들어 있습니다.

```bat
build.bat              :: dist\Santteut.exe 생성
build-installer.bat    :: dist\Santteut-Setup.exe 생성 (exe를 먼저 빌드)
```

`v1.0` 같은 태그를 푸시하면 GitHub Actions가 두 파일을 빌드해서 릴리스에 첨부합니다.

### 🗑️ 제거

*설정 → 앱 → 설치된 앱 → Santteut → 제거* (설치 버전) 또는 `Santteut.exe` 파일을 삭제하세요 (포터블 버전).

[↑ 맨 위로](#top)

---

<a id="tr"></a>
## 🇹🇷 Türkçe

> **산뜻** (*santteut*) Korecede "ferah, hafif ve derli toplu" anlamına gelir. Bilgisayarın da tam böyle hissettirmeli.

Gereksiz Windows servislerini, telemetriyi, reklamları, hazır uygulamaları ve yapay zekâ özelliklerini kapatan, sevimli ve kurulum derdi olmayan bir araç.

### ✨ Özellikler

- 🎀 **Sevimli pastel arayüz**: her madde kendi anahtarıyla bir kart. Gizli bir şey yok.
- 🔍 **Mevcut durumu gösterir**: zaten optimize edilmiş maddeler işaretlenir ve tekrar değiştirilmez.
- 🪟 **Windows 10 / 11'i tanır**: yapay zekâ ve Widgets seçenekleri yalnızca Windows 11'de çıkar. Windows 10'da "Haberler ve ilgi alanları" seçeneği bulunur.
- 🌏 **Otomatik dil**: sistem dilinden Korece, Türkçe veya İngilizce seçilir (diğer her dilde İngilizce).
- 🛟 **Önce güvenlik**: bir şey değiştirmeden önce sistem geri yükleme noktası oluşturmayı önerir. Riskli maddeler varsayılan olarak işaretsizdir.
- 📦 **İki kullanım yolu**: tek dosyalık taşınabilir `.exe` veya klasik kurulum dosyası.

### 📥 İndir

Son sürümü [**Releases**](../../releases) sayfasından indir:

| Dosya | Ne işe yarar |
|---|---|
| `Santteut-Setup.exe` | Kurulum dosyası. Başlat menüsü girişi, masaüstü kısayolu ve "Uygulamalar ve özellikler" kaydı ekler. |
| `Santteut.exe` | Taşınabilir sürüm. Çift tıkla, hiçbir şey kurulmaz. |

Servisleri ve sistem ayarlarını değiştirmek için yönetici izni gerektiğinden iki dosya da bu izni ister.

### 🧭 Nasıl kullanılır

1. **Santteut**'u çalıştır.
2. Kapatmak istediklerini işaretle. Kartlardaki **Ayrıntı**yı açarak içindeki tüm maddeleri görebilirsin.
3. **"Önce geri yükleme noktası oluştur"** açıkken **Uygula**'ya bas.
4. İşlem bitince bilgisayarı yeniden başlat.

### 🧹 Neleri kapatabilir

| Bölüm | Örnekler |
|---|---|
| ❀ Gereksiz servisler | Faks, Haritalar, Perakende Demo, Medya paylaşımı, Ebeveyn denetimi, Insider servisi, SysMain*, Hata raporlama* |
| ♡ Gizlilik & telemetri | Tanılama izleme, telemetri seviyesi, reklam kimliği, etkinlik geçmişi, telemetri görevleri |
| ☀ Performans & oyun | Teslim optimizasyonu, açılış gecikmesi, Game DVR, Edge arka plan çalışması, OneDrive otomatik başlatma |
| ✿ Görsel & arayüz | Başlat menüsü reklam ve önerileri, Başlat'ta Bing araması, Widgets (Win 11), Haberler ve ilgi alanları (Win 10) |
| ❖ Hazır uygulamalar | Haberler, Solitaire, Teams, Clipchamp, Cortana, Skype ve daha fazlası |
| ✦ Yapay zekâ (yalnızca Win 11) | Copilot, Recall, Click to Do, Copilot düğmesi |

\* *Varsayılan olarak işaretli gelmez. Bazı bilgisayarlarda işe yarayabilirler (örneğin HDD'de SysMain).*

### 🛡️ Güvenlik notları

- **Geri yükleme noktası:** bir şey yolunda gitmezse *Sistem Geri Yükleme*'yi kullan. Servisleri `services.msc` üzerinden de tekrar açabilirsin.
- **Sürpriz yok:** kaldırılan hazır uygulamalar Microsoft Store'dan tekrar yüklenebilir. OneDrive'ın yalnızca otomatik başlaması durdurulur, silinmez.
- **SmartScreen / antivirüs uyarısı:** dosyalar kod imzalı değil ve sistem ayarlarını değiştiren araçlar sık uyarı alır. Kaynak kodun tamamı bu depoda açık, okuyup kendin derleyebilirsin.

### 🔒 Güvenli mi? Şeffaflık

Hiçbir araç senin adına dürüstçe "virüssüzdür" diyemez. Bu yüzden kendin kontrol edebilmen için gereken her şey burada:

- **Açık kaynak:** tüm kod (`Santteut.cs`, `engine.ps1`, `installer/Setup.cs`) bu depoda. Çalıştırmadan önce okuyabilirsin.
- **Telemetri ve takip yok:** uygulama hiçbir veri toplamaz veya göndermez, ağ kodu da yoktur. (Widgets bileşenini kaldırırken Windows'un kendi `winget` aracı çağrılır.)
- **Yalnızca Windows'un kendi araçları:** PowerShell, `reg.exe` ve `sc.exe`. Nadiren, korumalı bir politika anahtarını yazmak için SYSTEM olarak çalışan geçici bir zamanlanmış görev oluşturur ve hemen siler. Antivirüslerin uyarı vermesinin nedenlerinden biri de bu tür davranışlardır.
- **Gördüğün kaynaktan derlenir:** sürüm dosyaları bu depodaki koddan GitHub Actions ile derlenir. İstersen kendin de derleyebilirsin (aşağıya bak).
- **İndirdiğini doğrula:** hash'i sürüm sayfasındaki `SHA256SUMS.txt` ile karşılaştır:
  ```bat
  certutil -hashfile Santteut-Setup.exe SHA256
  ```
- **Kendin tara:** dosyayı [VirusTotal](https://www.virustotal.com)'a yükle. Dosyalar kod imzalı olmadığı için birkaç motor yanlış alarm verebilir. Emin değilsen çalıştırma, kaynaktan kendin derle.

### 🔨 Kendin derle

Hiçbir şey kurman gerekmez. Derleyici Windows'la birlikte gelir.

```bat
build.bat              :: dist\Santteut.exe üretir
build-installer.bat    :: dist\Santteut-Setup.exe üretir (önce exe'yi derler)
```

`v1.0` gibi bir etiket (tag) gönderdiğinde GitHub Actions iki dosyayı da derleyip sürüme ekler.

### 🗑️ Kaldırma

*Ayarlar → Uygulamalar → Yüklü uygulamalar → Santteut → Kaldır* (kurulum sürümü) ya da `Santteut.exe` dosyasını sil (taşınabilir sürüm).

[↑ Başa dön](#top)

---

<div align="center">

Developed by **Merhabalarr** · [github.com/merhabalarrdev](https://github.com/merhabalarrdev)

</div>
