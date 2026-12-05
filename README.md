<a id="top"></a>

<div align="center">

<img src="Santteut.ico" width="128" alt="Santteut icon">

# 산뜻 · Santteut

**윈도우를 조금 더 가볍고 산뜻하게.**

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-D4638C?logo=windows&logoColor=white)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20한국어%20%7C%20TR-B5EAD7)
![Portable](https://img.shields.io/badge/no%20install%20needed-E6E6FA)
![Open source](https://img.shields.io/badge/source-open-6CCBA5)
![No telemetry](https://img.shields.io/badge/telemetry-none-FFD1DC)

</div>

## 🇰🇷 한국어

> **산뜻**은 가볍고 상쾌하다는 뜻의 우리말이에요. 복잡한 Windows 설정을 한곳에서 확인하고, 필요 없는 기능을 직접 골라 정리할 수 있도록 만들었어요. 소중한 PC를 조금 더 산뜻하게 쓰는 데 도움이 되길 바라요. 💛

### ✨ 주요 기능

- Windows 10과 Windows 11을 모두 지원해요.
- Windows 서비스, 원격 분석, 광고, 기본 앱, 일부 AI 기능을 선택해 끌 수 있어요.
- 항목별 현재 상태를 보여 주고, PC에 따라 영향이 있을 수 있는 설정은 기본적으로 선택하지 않아요.
- 한국어, 영어, 터키어를 시스템 언어에 맞춰 표시해요.
- 변경 전에 시스템 복원 지점을 만들 수 있어요.

### 📥 실행 파일 및 사용 방법

- `Santteut-Setup.exe`: 설치 프로그램이에요. 시작 메뉴와 바탕 화면에 바로 가기를 추가해요.
- `Santteut.exe`: 설치 없이 바로 실행하는 포터블 버전이에요.

Santteut을 실행하고 끄고 싶은 항목을 선택해 주세요. **“먼저 복원 지점 만들기”**를 켠 뒤 **적용**을 누르고, 작업이 끝나면 PC를 다시 시작하면 돼요. 시스템 설정을 바꾸려면 관리자 권한이 필요해요.

### 🧹 정리할 수 있는 항목

서비스 · 개인정보 및 원격 분석 · 성능 및 게임 · 시작 메뉴와 위젯 · 기본 앱 · Windows 11 AI 기능

### 🛡️ 안전과 투명성

- 문제가 생기면 시스템 복원이나 `services.msc`를 이용해 설정을 되돌릴 수 있어요. 제거한 기본 앱은 Microsoft Store에서 다시 설치할 수 있고, OneDrive는 삭제되지 않아요.
- 앱은 데이터를 수집하거나 전송하지 않으며 네트워크 코드도 포함하지 않아요. 위젯 구성 요소를 제거할 때는 Windows의 `winget`을 호출해요.
- PowerShell, `reg.exe`, `sc.exe`를 사용해요. 드물게 보호된 정책 키를 쓰기 위해 SYSTEM 권한의 임시 작업을 만들었다가 바로 삭제해요.
- 파일에 코드 서명이 없어 SmartScreen이나 백신이 경고할 수 있어요. 전체 소스 코드는 이 저장소에서 확인할 수 있어요. 파일은 [VirusTotal](https://www.virustotal.com)에서 검사할 수도 있어요.

### 🗑️ 제거

설치 버전은 *설정 → 앱 → 설치된 앱 → Santteut → 제거*에서 지워 주세요. 포터블 버전은 `Santteut.exe` 파일을 삭제하면 돼요.

---

<details>
<summary>🇬🇧 English — click to open</summary>

## English

> **산뜻** (*santteut*) is Korean for fresh, light and tidy. Santteut puts common Windows settings in one place so you can review them and choose what you want to turn off.

### Features

- Supports both Windows 10 and Windows 11.
- Review Windows services, telemetry, ads, built-in apps and some AI features.
- See the current state of each option. Items that may affect some PCs are unchecked by default.
- Korean, English and Turkish are selected based on your system language.
- Create a System Restore point before applying changes.

### Run Santteut

- `Santteut-Setup.exe`: installer that adds Start menu and desktop shortcuts.
- `Santteut.exe`: portable version; no installation needed.

Run Santteut and choose the items you want to turn off. Leave **“Create a restore point first”** enabled, select **Apply**, and restart your PC when it’s done. Administrator permission is required to change system settings.

### What it can change

Services · Privacy and telemetry · Performance and gaming · Start menu and Widgets · Built-in apps · Windows 11 AI features

### Safety and transparency

You can use System Restore or `services.msc` to reverse changes. Built-in apps can be reinstalled from the Microsoft Store. OneDrive is not uninstalled; only its automatic startup is disabled.

The app doesn’t collect or send data and contains no network code. Removing Widgets calls Windows’ own `winget` tool. Santteut uses PowerShell, `reg.exe` and `sc.exe`; in rare cases it briefly creates and removes a scheduled task running as SYSTEM to write a protected policy key.

The files are not code-signed, so SmartScreen or antivirus software may warn you. The source code is available in this repository. You can also scan the files with [VirusTotal](https://www.virustotal.com).

### Uninstall

For the installer version, go to *Settings → Apps → Installed apps → Santteut → Uninstall*. For the portable version, delete `Santteut.exe`.

</details>

<details>
<summary>🇹🇷 Türkçe — açmak için tıkla</summary>

## Türkçe

> **산뜻** (*santteut*), Korecede ferah, hafif ve derli toplu anlamına geliyor. Santteut, Windows ayarlarını tek yerde görüp ihtiyacın olmayanları seçerek kapatmana yardımcı olur.

### Özellikler

- Hem Windows 10'u hem Windows 11'i destekler.
- Windows servislerini, telemetriyi, reklamları, yerleşik uygulamaları ve bazı yapay zekâ özelliklerini gözden geçirebilirsin.
- Her seçeneğin mevcut durumunu görebilirsin. Bazı bilgisayarlarda sorun çıkarabilecek maddeler varsayılan olarak seçili değildir.
- Sistem diline göre Korece, Türkçe veya İngilizce açılır.
- Değişikliklerden önce sistem geri yükleme noktası oluşturabilirsin.

### Santteut'u çalıştır

- `Santteut-Setup.exe`: Başlat menüsüne ve masaüstüne kısayol ekleyen kurulum dosyası.
- `Santteut.exe`: kurulum gerektirmeden çalışan taşınabilir sürüm.

Santteut'u çalıştırıp kapatmak istediklerini seç. **“Önce geri yükleme noktası oluştur”** seçeneğini açık bırak, **Uygula**'ya bas ve işlem bitince bilgisayarı yeniden başlat. Sistem ayarlarını değiştirmek için yönetici izni gerekir.

### Neleri değiştirebilir

Servisler · Gizlilik ve telemetri · Performans ve oyun · Başlat menüsü ve Widgets · Yerleşik uygulamalar · Windows 11 AI özellikleri

### Güvenlik ve şeffaflık

Değişiklikleri Sistem Geri Yükleme veya `services.msc` ile geri alabilirsin. Yerleşik uygulamalar Microsoft Store'dan yeniden kurulabilir. OneDrive silinmez; yalnızca otomatik başlaması kapatılır.

Uygulama veri toplamaz veya göndermez, ağ kodu da içermez. Widgets kaldırılırken Windows'un kendi `winget` aracı çağrılır. Santteut PowerShell, `reg.exe` ve `sc.exe` kullanır. Nadiren korumalı bir politika anahtarı için SYSTEM olarak çalışan geçici bir görev oluşturup hemen siler.

Dosyalar kod imzalı olmadığı için SmartScreen veya antivirüs uyarı gösterebilir. Kaynak kod bu depoda bulunur. Dosyaları [VirusTotal](https://www.virustotal.com) ile de tarayabilirsin.

### Kaldırma

Kurulum sürümünü *Ayarlar → Uygulamalar → Yüklü uygulamalar → Santteut → Kaldır* yoluyla kaldır. Taşınabilir sürüm için `Santteut.exe` dosyasını silmen yeterli.

</details>

---

<div align="center">

Developed by **Merhabalarr**

</div>
