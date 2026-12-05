<div align="center">

<img src="Santteut.ico" width="128" alt="Santteut icon">

# 산뜻 · Santteut

**A lighter, fresher Windows experience.**  
**윈도우를 조금 더 가볍고 산뜻하게.**  
**Windows'u biraz daha hafif ve ferah kullan.**

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-D4638C?logo=windows&logoColor=white)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20한국어%20%7C%20TR-B5EAD7)
![Portable](https://img.shields.io/badge/no%20install%20needed-E6E6FA)
![Open source](https://img.shields.io/badge/source-open-6CCBA5)
![No telemetry](https://img.shields.io/badge/telemetry-none-FFD1DC)

[**English**](#en) · [**한국어**](#ko) · [**Türkçe**](#tr)

</div>

---

<a id="en"></a>
## 🇬🇧 English

> **산뜻** (*santteut*) is a Korean word for something fresh, light and tidy. That’s the kind of feel I wanted this tool to bring to your PC.

Santteut lets you review and turn off Windows services, telemetry settings, ads, built-in apps and some AI features you may not need. The options are shown in one place, so you can decide what to change.

### ✨ Features

- 🎀 **A clear, friendly interface**: each option has its own card and switch.
- 🔍 **Shows the current state**: items that are already in the selected state are identified and left alone.
- 🪟 **Works with Windows 10 and 11**: AI and Widgets options appear on Windows 11. Windows 10 has a separate option for “News and interests.”
- 🌏 **Picks a language automatically**: Korean, Turkish or English, based on your system language. Other languages use English.
- 🛟 **A restore point before changes**: you can create one before applying changes. Items that may affect some PCs are unchecked by default.
- 📦 **Two ways to run it**: use the portable `.exe` or the standard installer.

### 📥 Download

Download the latest files from the [**Releases**](../../releases) page:

| File | Description |
|---|---|
| `Santteut-Setup.exe` | Installer. Adds a Start menu entry, a desktop shortcut and an entry under *Apps & features*. |
| `Santteut.exe` | Portable version. Run it directly; nothing is installed. |

Both versions ask for administrator permission because changing services and system settings requires it.

### 🧭 How to use it

1. Run **Santteut**.
2. Select the items you want to turn off. Open **Details** on a card to see what it includes.
3. Leave **“Create a restore point first”** enabled, then select **Apply**.
4. Restart your PC when the changes are finished.

### 🧹 What you can turn off

| Section | Examples |
|---|---|
| ❀ Services you may not need | Fax, Maps, Retail Demo, Media sharing, Parental controls, Insider service, SysMain*, Error reporting* |
| ♡ Privacy & telemetry | Diagnostics tracking, telemetry level, advertising ID, activity history, telemetry tasks |
| ☀ Performance & gaming | Delivery Optimization, startup delay, Game DVR, Edge background activity, OneDrive auto-start |
| ✿ Appearance & interface | Start menu ads and suggestions, Bing search in Start, Widgets (Win 11), News and interests (Win 10) |
| ❖ Built-in apps | News, Solitaire, Teams, Clipchamp, Cortana, Skype and more |
| ✦ AI (Windows 11 only) | Copilot, Recall, Click to Do, Copilot button |

\* *These are unchecked by default. They can be useful on some PCs—for example, SysMain on a hard drive.*

### 🛡️ Safety notes

- **Restore point:** if something doesn’t work as expected, use *System Restore*. You can also turn services back on in `services.msc`.
- **Apps and OneDrive:** removed built-in apps can be installed again from the Microsoft Store. Santteut only stops OneDrive from starting automatically; it does not uninstall it.
- **SmartScreen or antivirus warnings:** the files aren’t code-signed, and tools that change system settings can trigger warnings. The full source code is in this repository if you want to review it or build the app yourself.

### 🔒 Safety and transparency

A promise alone can’t verify that a file is safe, so here are a few ways to check Santteut for yourself:

- **Open source:** the full code (`Santteut.cs`, `engine.ps1`, `installer/Setup.cs`) is in this repository. You can review it before running the app.
- **No telemetry or tracking:** the app doesn’t collect or send data, and it contains no network code. Removing the Widgets component does call Windows’ own `winget` tool.
- **Windows tools:** Santteut uses PowerShell, `reg.exe` and `sc.exe`. In rare cases, it briefly creates a scheduled task running as SYSTEM to write a protected policy key, then removes the task. This is one reason antivirus software may flag the app.
- **Built from the published source:** GitHub Actions builds the release files from this repository. You can build them yourself too; see below.
- **Check your download:** compare its hash with `SHA256SUMS.txt` on the release page:
  ```bat
  certutil -hashfile Santteut-Setup.exe SHA256
  ```
- **Scan it yourself:** you can upload the file to [VirusTotal](https://www.virustotal.com). Since the files aren’t code-signed, a few scanners may report a false positive. If you’re unsure, don’t run the file; build it from source instead.

### 🔨 Build it yourself

There’s nothing extra to install; Windows already includes the compiler.

```bat
build.bat              :: creates dist\Santteut.exe
build-installer.bat    :: creates dist\Santteut-Setup.exe (builds the exe first)
```

Push a tag such as `v1.0`, and GitHub Actions will build both files and attach them to the release.

### 🗑️ Uninstall

For the installer version, go to *Settings → Apps → Installed apps → Santteut → Uninstall*. For the portable version, delete `Santteut.exe`.

[↑ Back to top](#top)

---

<a id="ko"></a>
## 🇰🇷 한국어

> **산뜻**은 상쾌하고 가볍고 말끔한 느낌을 주는 우리말이에요. 우리 소중한 PC도 조금 더 산뜻하게 쓸 수 있도록, 꼭 필요하지 않은 Windows 항목을 직접 확인하고 정리할 수 있게 만들었어요.

Windows 서비스, 원격 분석 설정, 광고, 기본 앱, 일부 AI 기능을 한곳에서 살펴보고 필요한 것만 골라 끌 수 있는 작은 도구예요. 복잡한 설정을 하나씩 찾아다니지 않아도 되도록, 보기 쉽게 정리해 두었어요.

### ✨ 이런 기능이 있어요

- 🎀 **한눈에 보기 쉬운 화면**: 항목마다 카드와 스위치가 있어요.
- 🔍 **현재 상태 표시**: 이미 원하는 상태인 항목은 알아보기 쉽게 보여 주고, 불필요하게 다시 바꾸지 않아요.
- 🪟 **Windows 10 / 11 구분**: AI와 위젯 항목은 Windows 11에서만 보여요. Windows 10에는 “뉴스 및 관심사” 항목이 있어요.
- 🌏 **시스템 언어에 맞춰 표시**: 한국어, 터키어, 영어를 자동으로 골라요. 그 외 언어는 영어로 표시돼요.
- 🛟 **복원 지점 선택 가능**: 설정을 바꾸기 전에 시스템 복원 지점을 만들 수 있어요. PC에 따라 영향을 줄 수 있는 항목은 기본적으로 선택되어 있지 않아요.
- 📦 **편한 방식으로 실행**: 설치 없이 실행하는 포터블 `.exe`와 일반 설치 프로그램 중에서 고를 수 있어요.

### 📥 다운로드

[**Releases**](../../releases) 페이지에서 최신 파일을 받아 주세요.

| 파일 | 설명 |
|---|---|
| `Santteut-Setup.exe` | 설치 프로그램이에요. 시작 메뉴와 바탕 화면에 바로 가기를 만들고, *앱 및 기능*에도 등록해요. |
| `Santteut.exe` | 포터블 버전이에요. 실행만 하면 되고, 따로 설치할 필요가 없어요. |

서비스와 시스템 설정을 바꾸려면 관리자 권한이 필요해서 두 파일 모두 권한을 요청해요.

### 🧭 사용 방법

1. **Santteut**을 실행해 주세요.
2. 끄고 싶은 항목을 선택해요. 카드의 **자세히**를 누르면 안에 포함된 항목을 볼 수 있어요.
3. **“먼저 복원 지점 만들기”**를 켜 둔 다음 **적용**을 눌러 주세요.
4. 작업이 끝나면 PC를 다시 시작해 주세요.

천천히 살펴보고 필요한 항목만 골라도 괜찮아요. PC 설정은 한 번 더 확인하고 바꾸는 편이 마음 편하니까요.

### 🧹 끌 수 있는 항목

| 구역 | 예시 |
|---|---|
| ❀ 필요하지 않을 수 있는 서비스 | 팩스, 지도, 매장 데모, 미디어 공유, 자녀 보호, Insider 서비스, SysMain*, 오류 보고* |
| ♡ 개인정보 보호 & 원격 분석 | 진단 추적, 원격 분석 수준, 광고 ID, 활동 기록, 원격 분석 작업 |
| ☀ 성능 & 게임 | 전송 최적화, 시작 지연, Game DVR, Edge 백그라운드 실행, OneDrive 자동 시작 |
| ✿ 화면 & 인터페이스 | 시작 메뉴 광고 및 추천, 시작 메뉴 Bing 검색, 위젯 (Win 11), 뉴스 및 관심사 (Win 10) |
| ❖ 기본 앱 | 뉴스, 솔리테어, Teams, Clipchamp, Cortana, Skype 등 |
| ✦ AI (Windows 11 전용) | Copilot, Recall, Click to Do, Copilot 버튼 |

\* *기본적으로 선택되어 있지 않아요. PC 환경에 따라 유용할 수도 있어요. 예를 들어 HDD에서는 SysMain이 도움이 될 수 있습니다.*

### 🛡️ 안전 안내

- **복원 지점:** 설정을 바꾼 뒤 문제가 생기면 *시스템 복원*을 이용해 주세요. 서비스는 `services.msc`에서도 다시 켤 수 있어요.
- **앱과 OneDrive:** 제거한 기본 앱은 Microsoft Store에서 다시 설치할 수 있어요. OneDrive는 자동 시작만 꺼지고, 앱 자체가 삭제되지는 않아요.
- **SmartScreen 또는 백신 경고:** 파일에 코드 서명이 없어서 Windows나 백신 프로그램이 경고할 수 있어요. 시스템 설정을 바꾸는 도구에서 종종 나타나는 일이에요. 전체 소스 코드는 이 저장소에서 확인하고 직접 빌드할 수 있어요.

### 🔒 안전과 투명성

“안전하다”는 말만 믿기보다는 직접 확인하실 수 있도록 확인 방법을 적어 두었어요.

- **오픈 소스:** 전체 코드(`Santteut.cs`, `engine.ps1`, `installer/Setup.cs`)가 이 저장소에 공개되어 있어요. 실행 전에 살펴볼 수 있습니다.
- **원격 분석이나 추적 없음:** 앱은 데이터를 수집하거나 전송하지 않고, 네트워크 코드도 포함하지 않아요. 위젯 구성 요소를 제거할 때는 Windows 자체의 `winget` 도구를 호출해요.
- **Windows 기본 도구 사용:** PowerShell, `reg.exe`, `sc.exe`를 사용해요. 드물게 보호된 정책 키를 쓰기 위해 SYSTEM 권한으로 실행되는 예약 작업을 잠시 만들었다가 바로 삭제해요. 이런 동작 때문에 백신이 경고할 수도 있어요.
- **공개된 소스로 빌드:** 릴리스 파일은 이 저장소의 코드로 GitHub Actions가 빌드해요. 직접 빌드하는 방법도 아래에 적어 두었어요.
- **다운로드 확인:** 릴리스 페이지의 `SHA256SUMS.txt`와 파일의 해시를 비교해 주세요.
  ```bat
  certutil -hashfile Santteut-Setup.exe SHA256
  ```
- **직접 검사:** 파일을 [VirusTotal](https://www.virustotal.com)에 올려 검사할 수 있어요. 코드 서명이 없어서 일부 검사 엔진이 오탐을 낼 수 있습니다. 확신이 서지 않는다면 실행하지 말고 소스에서 직접 빌드해 주세요.

### 🔨 직접 빌드하기

따로 설치할 것은 없어요. Windows에 컴파일러가 포함되어 있습니다.

```bat
build.bat              :: dist\Santteut.exe 생성
build-installer.bat    :: dist\Santteut-Setup.exe 생성 (먼저 exe를 빌드해요)
```

`v1.0` 같은 태그를 푸시하면 GitHub Actions가 두 파일을 빌드해 릴리스에 첨부해요.

### 🗑️ 제거

설치 버전은 *설정 → 앱 → 설치된 앱 → Santteut → 제거*에서 지울 수 있어요. 포터블 버전은 `Santteut.exe` 파일을 삭제하면 됩니다.

소중한 PC를 조금 더 편하게 쓰는 데 작은 도움이 되었으면 해요. 사용해 주셔서 고맙습니다. 💛

[↑ 맨 위로](#top)

---

<a id="tr"></a>
## 🇹🇷 Türkçe

> **산뜻** (*santteut*), Korecede ferah, hafif ve derli toplu anlamına geliyor. Adını, bilgisayarını kullanırken de bu hissi vermesini istediğim için seçtim.

Santteut, Windows servisleri, telemetri ayarları, reklamlar, yerleşik uygulamalar ve bazı yapay zekâ özellikleri arasından kapatmak istediklerini seçebileceğin küçük bir araç. Seçenekleri tek yerde gösteriyor; neyi değiştireceğine sen karar veriyorsun.

### ✨ Özellikler

- 🎀 **Anlaşılır arayüz**: her seçenek kendi kartında ve anahtarında gösterilir.
- 🔍 **Mevcut durumu gösterir**: zaten seçtiğin durumda olan maddeleri belirtir ve yeniden değiştirmez.
- 🪟 **Windows 10 ve 11'i tanır**: yapay zekâ ve Widgets seçenekleri Windows 11'de görünür. Windows 10'da “Haberler ve ilgi alanları” seçeneği bulunur.
- 🌏 **Dili otomatik seçer**: sistem diline göre Korece, Türkçe veya İngilizce kullanılır. Diğer dillerde İngilizce açılır.
- 🛟 **Geri yükleme noktası seçeneği**: değişikliklerden önce bir sistem geri yükleme noktası oluşturabilirsin. Bazı bilgisayarlarda sorun çıkarabilecek maddeler varsayılan olarak seçili gelmez.
- 📦 **İki çalıştırma seçeneği**: kurulum gerektirmeyen taşınabilir `.exe` veya klasik kurulum dosyası.

### 📥 İndir

En güncel dosyaları [**Releases**](../../releases) sayfasında bulabilirsin:

| Dosya | Açıklama |
|---|---|
| `Santteut-Setup.exe` | Kurulum dosyası. Başlat menüsüne ve masaüstüne kısayol ekler; *Uygulamalar ve özellikler* bölümünde de görünür. |
| `Santteut.exe` | Taşınabilir sürüm. Çalıştırman yeterli, kurulum yapmaz. |

Servisleri ve sistem ayarlarını değiştirmek için yönetici izni gerektiğinden iki sürüm de bu izni ister.

### 🧭 Nasıl kullanılır

1. **Santteut**'u çalıştır.
2. Kapatmak istediğin maddeleri seç. Bir karttaki **Ayrıntılar** bölümünü açarak içerdiği seçenekleri görebilirsin.
3. **“Önce geri yükleme noktası oluştur”** seçeneğini açık bırakıp **Uygula**'ya bas.
4. İşlem tamamlanınca bilgisayarı yeniden başlat.

Acele etmeden gözden geçir; sadece değiştirmek istediklerini seçebilirsin.

### 🧹 Neleri kapatabilirsin

| Bölüm | Örnekler |
|---|---|
| ❀ İhtiyaç duymayabileceğin servisler | Faks, Haritalar, Perakende Demo, Medya paylaşımı, Ebeveyn denetimi, Insider servisi, SysMain*, Hata raporlama* |
| ♡ Gizlilik ve telemetri | Tanılama izleme, telemetri seviyesi, reklam kimliği, etkinlik geçmişi, telemetri görevleri |
| ☀ Performans ve oyun | Teslim İyileştirmesi, açılış gecikmesi, Game DVR, Edge'in arka planda çalışması, OneDrive'ın otomatik başlatılması |
| ✿ Görünüm ve arayüz | Başlat menüsü reklamları ve önerileri, Başlat'ta Bing araması, Widgets (Win 11), Haberler ve ilgi alanları (Win 10) |
| ❖ Yerleşik uygulamalar | Haberler, Solitaire, Teams, Clipchamp, Cortana, Skype ve diğerleri |
| ✦ Yapay zekâ (yalnızca Windows 11) | Copilot, Recall, Click to Do, Copilot düğmesi |

\* *Varsayılan olarak seçili değiller. Bazı bilgisayarlarda işe yarayabilirler; örneğin HDD kullanılan sistemlerde SysMain.*

### 🛡️ Güvenlik notları

- **Geri yükleme noktası:** bir şey beklediğin gibi çalışmazsa *Sistem Geri Yükleme*'yi kullanabilirsin. Servisleri `services.msc` üzerinden de yeniden açabilirsin.
- **Uygulamalar ve OneDrive:** kaldırılan yerleşik uygulamalar Microsoft Store'dan yeniden kurulabilir. OneDrive silinmez; yalnızca otomatik başlaması durdurulur.
- **SmartScreen veya antivirüs uyarısı:** dosyalar kod imzalı değil. Windows ya da antivirüs yazılımı, sistem ayarlarını değiştiren araçlar için uyarı gösterebilir. Kaynak kodun tamamı bu depoda; istersen okuyup kendin derleyebilirsin.

### 🔒 Güvenlik ve şeffaflık

Bir dosyanın güvenli olduğunu yalnızca söz vererek kanıtlayamayız. Santteut'u kendin kontrol edebilmen için gereken bilgileri burada bulabilirsin:

- **Açık kaynak:** tüm kod (`Santteut.cs`, `engine.ps1`, `installer/Setup.cs`) bu depoda. Çalıştırmadan önce inceleyebilirsin.
- **Telemetri ve takip yok:** uygulama veri toplamaz veya göndermez; ağ kodu da içermez. Widgets bileşeni kaldırılırken Windows'un kendi `winget` aracı çağrılır.
- **Windows araçları:** PowerShell, `reg.exe` ve `sc.exe` kullanılır. Nadir durumlarda korumalı bir politika anahtarını yazmak için SYSTEM olarak çalışan geçici bir görev oluşturulur ve hemen silinir. Antivirüslerin uyarı vermesinin nedenlerinden biri bu davranış olabilir.
- **Yayınlanan kaynak koddan derlenir:** sürüm dosyaları bu depodaki koddan GitHub Actions ile oluşturulur. İstersen aşağıdaki adımlarla kendin de derleyebilirsin.
- **İndirdiğin dosyayı doğrula:** hash değerini sürüm sayfasındaki `SHA256SUMS.txt` ile karşılaştır:
  ```bat
  certutil -hashfile Santteut-Setup.exe SHA256
  ```
- **Kendin tara:** dosyayı [VirusTotal](https://www.virustotal.com) ile tarayabilirsin. Kod imzası olmadığı için bazı tarayıcılar yanlış alarm verebilir. Emin değilsen çalıştırma; kaynak koddan kendin derle.

### 🔨 Kendin derle

Ek bir şey kurman gerekmiyor; derleyici Windows'ta hazır geliyor.

```bat
build.bat              :: dist\Santteut.exe oluşturur
build-installer.bat    :: dist\Santteut-Setup.exe oluşturur (önce exe'yi derler)
```

### 🗑️ Kaldırma

Kurulum sürümünü *Ayarlar → Uygulamalar → Yüklü uygulamalar → Santteut → Kaldır* yoluyla kaldırabilirsin. Taşınabilir sürümü kaldırmak için `Santteut.exe` dosyasını silmen yeterli.

[↑ Başa dön](#top)

---

<div align="center">

Developed by **Merhabalarr** · [github.com/merhabalarrdev](https://github.com/merhabalarrdev)

</div>
