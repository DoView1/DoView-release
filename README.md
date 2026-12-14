# 두뷰 (DoView)

<p align="center">
  <img src="icon.png" alt="DoView Icon" width="128">
</p>

<p align="center">
  <strong>무료 로컬 이미지·문서 뷰어</strong><br>
  웹툰, 만화, 사진, 전자책과 텍스트를 한곳에서 읽으세요.
</p>

<p align="center">
  <a href="#download-ko"><strong>다운로드</strong></a> ·
  <a href="#english">English</a> ·
  <a href="https://github.com/DoView1/DoView-release/issues">문의·오류 제보</a>
</p>

이 저장소에서 DoView 공식 배포 파일과 사용 안내를 확인할 수 있습니다. **Windows와 Linux는 1.4.3**, **macOS는 1.4.0**을 선택하세요.

<a id="download-ko"></a>

## 📦 다운로드

| 운영체제 | 버전 | 다운로드 |
| --- | --- | --- |
| Windows x64 | 1.4.3 | [설치 EXE](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-Setup-1.4.3.exe) · [오프라인 설치 + WebView2](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-Setup-1.4.3-Offline-x64.exe) · [포터블 ZIP](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView.v1.4.3.zip) |
| Windows x64 · Microsoft Store | 1.4.3.0 | [스토어에서 설치](https://apps.microsoft.com/detail/9NCQ91P0RMMW) |
| Linux x86-64 | 1.4.3 | [DEB](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-1.4.3-linux-amd64.deb) · [AppImage](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-1.4.3-linux-x86_64.AppImage) · [포터블 tar.gz](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-1.4.3-linux-x64.tar.gz) |
| macOS · Apple Silicon | 1.4.0 | [DMG](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-arm64.dmg) · [포터블 ZIP](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-arm64.zip) |
| macOS · Intel | 1.4.0 | [DMG](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-x64.dmg) · [포터블 ZIP](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-x64.zip) |

[최신 릴리스](https://github.com/DoView1/DoView-release/releases/latest) · [1.4.3 변경 사항](https://github.com/DoView1/DoView-release/releases/tag/v1.4.3) · [SHA-256 체크섬](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/SHA256SUMS.txt)

일반 열람에는 계정이나 AI 엔진이 필요하지 않습니다. 선택형 로컬 AI 엔진은 **Windows x64 전용**입니다. Microsoft Store의 패키지 버전 1.4.3.0에는 앱 1.4.3이 들어 있습니다.

GitHub의 Windows 설치 파일은 미서명입니다. 내려받은 EXE를 확인하려면 PowerShell에서 `Get-FileHash .\DoView-Setup-1.4.3.exe`를 실행하고 위 체크섬과 비교해 주세요.

### 설치와 업데이트

- **Windows 설치형** · EXE를 실행하세요. WebView2가 없는 PC에서 인터넷 연결 없이 설치하려면 오프라인 설치 파일을 사용하세요. GitHub 설치판은 앱 설정에서 업데이트를 받고 재시작할 수 있습니다. Store 설치판은 Microsoft Store에서 업데이트합니다.
- **Windows 포터블** · ZIP 전체를 새 폴더에 풀고 최상위 `DoView.exe`를 실행하세요. 설정과 읽기 기록은 그 옆의 `Data` 폴더에 저장됩니다. 1.3.2 이상은 앱 내 업데이트를 지원합니다. 수동으로 업데이트할 때는 앱을 종료하고 **기존 `Data` 폴더를 보존**하세요.
- **Linux** · glibc 2.35 이상, GTK 3, WebKitGTK 4.1이 필요합니다. Ubuntu에서는 `libwebkit2gtk-4.1-0`을 설치하세요. DEB는 배포판의 패키지 관리자로 설치하고, AppImage는 실행 권한을 준 뒤 여세요. 포터블은 tar.gz 전체를 풀고 `./doview`를 실행하세요. AppImage는 사용자 설정 폴더, tar.gz는 앱 옆 `Data` 폴더를 사용합니다.
- **macOS** · macOS 13.5 이상에서 칩에 맞는 DMG를 열고 앱을 응용 프로그램 폴더로 옮기세요. 포터블은 ZIP 전체를 쓰기 가능한 폴더에 풀고 `doview-portable.json`을 앱 옆에 두세요. 첫 실행 후 그곳에 `Data`가 생겼는지 확인하세요. **Mac 앱은 임시 서명(ad hoc) 상태이며 Apple Developer ID 서명과 공증이 없어 첫 실행이 차단될 수 있습니다.**
- **Linux와 macOS 업데이트** · 이 페이지에서 운영체제에 맞는 파일을 내려받으세요. Mac에서는 위 표의 1.4.0을 사용하세요. 포터블을 교체할 때는 기존 `Data` 폴더를 보존하세요.

## ✨ 주요 기능

- **통합 열기** · Windows와 Linux에서 `Ctrl+O`로 파일과 폴더를 한 창에서 선택할 수 있습니다. 압축 파일도 그대로 여세요. 페이지 모드에서 재생을 누르면 슬라이드 쇼가 시작됩니다.
- **웹 이미지** · 상단 탭을 더블클릭하거나 사이드바에 공개 주소를 붙여넣으세요. 목록을 먼저 보거나 바로 읽을 수 있습니다. `/album/1~10` 또는 `?page=1~3`처럼 숫자 범위를 넣으면 최대 20개 문서를 한 번에 조회할 수 있습니다.
- **웹 라이브러리** · 웹 폴더에 이미지 주소를 모으고 작품의 제목과 표지를 고르세요. 연재의 새 회차를 확인하거나 작품을 오프라인으로 저장할 수 있습니다. 이 기능은 Windows와 Linux 1.4.3에서 제공합니다.
- **주소와 개인정보** · 사이트와 이미지 서버에 직접 접속합니다. 로그인이 필요하거나 스크립트로만 표시되는 페이지는 열리지 않을 수 있습니다. 저장한 주소와 쿼리가 평문으로 남을 수 있습니다. 개인 정보가 없는 공개 주소를 사용하세요.

- **다양한 읽기 방식** · 페이지·이어서 스크롤·격자 보기, 한 쪽·두 쪽 보기, 좌→우·우→좌 읽기, 자동 스크롤과 전체 화면을 지원합니다. 새 설정의 기본 맞춤은 **화면 전체 맞춤**이며 기존에 저장한 설정은 유지합니다.
- **문서와 전자책** · PDF, EPUB, DOCX, 텍스트를 열고 검색합니다. PDF는 문서 보기와 텍스트 보기, EPUB는 원본 보기와 읽기 보기를 제공합니다. 텍스트 읽기에서는 글꼴·글자 크기·줄 간격·본문 너비·배경을 조절할 수 있습니다.
- **라이브러리와 이어 읽기** · 최근 항목, 북마크, 즐겨찾기와 읽던 위치를 관리합니다. 여러 문서를 탭으로 열고 다시 읽던 곳으로 돌아갈 수 있습니다.
- **메모와 주석** · 읽는 내용에 메모·강조·그림을 남기고, 글과 그림을 함께 담은 `.doview` 작업 파일을 저장하거나 다시 엽니다.
- **이미지 도구** · 밝기·대비·채도·선명도 조정, 회전·확대/축소, EXIF/IPTC 메타데이터 보기를 지원합니다.
- **음성 읽기** · 텍스트를 음성으로 읽습니다. 사용 가능한 음성과 언어는 운영체제와 설치된 음성에 따라 달라집니다.
- **화면과 언어** · V2·Classic 디자인, 화이트·다크·아이보리·블랙 테마와 단축키 변경을 지원합니다. V2가 기본 디자인입니다.

### 지원 파일

| 종류 | 형식 |
| --- | --- |
| 이미지 | JPG/JPEG, PNG, GIF, WebP, BMP, AVIF, HEIC/HEIF, JXL, SVG, ICO/CUR, TIFF/TIF, APNG, PJPEG/PJP, DIB |
| 압축 파일 | ZIP/CBZ, 7Z/CB7, RAR/CBR, TAR/CBT, GZ, XZ, BZ2 |
| 문서·전자책 | PDF, EPUB, DOCX |
| 텍스트 | TXT, MD/Markdown, LOG, JSON/JSONL/NDJSON, CSV/TSV, YAML, TOML, INI, XML 등 |
| DoView 작업 | `.doview` |

압축 파일은 직접 열어 내부의 지원 콘텐츠를 읽을 수 있습니다. CSV·JSON 같은 파일은 텍스트로 표시합니다. 문서의 구성·사용 글꼴·보호 방식에 따라 원본 프로그램과 표시가 다를 수 있습니다.

**UI 언어 18개**를 지원합니다. 한국어, 영어, 일본어, 중국어 간체·번체, 독일어, 스페인어, 프랑스어, 이탈리아어, 러시아어, 태국어, 아랍어, 네덜란드어, 브라질 포르투갈어, 폴란드어, 터키어, 인도네시아어, 베트남어를 선택할 수 있습니다. 아랍어 문구를 제공하며 화면 전체의 오른쪽→왼쪽 배치는 부분 지원합니다.

## 🤖 선택형 로컬 AI — Windows x64

**설정 → AI 서비스**에서 로컬 E4B Q4 엔진을 다운로드하거나 호환되는 기존 엔진을 연결합니다. API 키나 별도 Python 설치는 필요하지 않습니다.

- **이미지 번역** · 이미지 속 영어·일본어를 OCR로 읽어 번역합니다. UI 언어 지원과 이미지 원문 인식 언어는 서로 다릅니다.
- **텍스트 AI** · 텍스트 번역, 요약, 문서 내용에 관한 질문을 지원합니다.
- **설치 용량** — 처음에는 약 **11.28 GB**를 받으며 약 **11.55 GB**의 여유 공간이 필요합니다. 이전 공개 엔진의 파일이 온전하면 약 **17.87 MB**만 받습니다. 저장한 번역과 캐시에는 별도 공간이 필요합니다. 다운로드는 취소하거나 앱을 다시 시작한 뒤 이어받을 수 있습니다.
- **저장 위치와 가속** — 설정에서 엔진을 받을 폴더를 고를 수 있습니다. 외장 드라이브는 NTFS나 exFAT를 사용하세요. 엔진을 삭제한 뒤에도 저장한 번역은 열 수 있습니다. 메모리 8 GB PC에서는 한 쪽 번역에 1~2분이 걸릴 수 있습니다. 자동 가속에서 문제가 생기면 AI 설정에서 CPU를 선택하세요.
- **처리 방식** · 설치 후 AI 처리는 이 컴퓨터에서 수행합니다. 실행 가능 여부와 속도는 RAM·GPU·드라이버 등에 따라 달라지며, 번역·인식·요약 결과는 틀릴 수 있습니다.

기본 파일 열람에는 AI 엔진을 설치하지 않아도 됩니다. 앱·엔진 업데이트 확인과 다운로드에는 인터넷을 사용합니다.

[AI 구성요소 이용 조건](https://github.com/DoView1/DoView-ai-engine/blob/main/TERMS.md) · [OCR 대응 소스](https://github.com/DoView1/DoView-ai-engine/blob/main/SOURCES.md)

## ⌨️ 기본 단축키

Windows·Linux 공개판의 기본값입니다. 앱의 **단축키 설정**에서 변경할 수 있으며, `H`로 현재 보기의 도움말을 확인할 수 있습니다. 텍스트 입력 중에는 일부 단축키가 동작하지 않습니다.

| 단축키 | 기능 |
| --- | --- |
| `Ctrl+O` / `Ctrl+Shift+O` | 열기 / 폴더만 열기 |
| `Ctrl+Tab` | 사이드바 열기·닫기 |
| `L` | 라이브러리 열기·닫기 |
| `B` | 현재 문서 북마크 켜기·끄기 |
| `Space` / `Shift+Space` | 앞으로 / 뒤로 읽기 이동 — 보기 방식에 따라 스크롤 또는 페이지 전환 |
| `A` | 자동 스크롤 켜기·끄기 |
| `←` / `→` | 자동 스크롤 속도 낮추기 / 높이기 |
| `I` | 정보 패널 열기·닫기 |
| `D` | 밝은 테마 / 어두운 테마 전환 |
| `F11` | 전체 화면 전환 |
| `H` | 단축키 도움말 |
| `Esc` | 전체 화면·젠 모드에서 나오기 또는 열린 보조 패널 닫기 |

같은 키도 현재 콘텐츠에 따라 다르게 동작합니다.

| 단축키 | 이미지 보기 | 텍스트 읽기 |
| --- | --- | --- |
| `T` | 이미지 번역 패널 (Windows x64) | 텍스트 AI 도구 (Windows x64) |
| `F` | 이미지 필터 | 텍스트 설정 |
| `V` | 보기 방식 전환 | 본문 너비 전환 |
| `R` | 이미지 회전 | 글꼴 전환 |
| `+` / `-` / `0` | 확대 / 축소 / 초기화 | 글자 크기 조절 / 초기화 |
| `Ctrl+F` | — | 문서 내 텍스트 검색 |
| `M` | — | 음성 읽기 패널 |

PDF·DOCX·EPUB의 문서/원본 보기에서는 일부 동작이 다릅니다. 예를 들어 EPUB 원본 보기의 `R`은 표시 방식을 바꾸고, 문서 보기의 `+`·`-`는 배율을 조절합니다. 전체 목록과 적용 범위는 앱의 도움말을 기준으로 확인해 주세요.

## 💬 문의·개인정보·후원

오류나 기능 제안은 [GitHub Issues](https://github.com/DoView1/DoView-release/issues)에 남겨 주세요. 사용 버전, 운영체제, 파일 형식과 재현 순서를 적어 주시면 확인에 도움이 됩니다. 공개 이슈에는 개인 문서나 민감한 정보를 올리지 마세요.

[개인정보 처리방침](PRIVACY.md) · 개인정보 문의 [yym0760@gmail.com](mailto:yym0760@gmail.com)

두뷰가 도움이 되셨다면 [후원](https://ctee.kr/place/doview) 또는 [Buy Me a Coffee](https://buymeacoffee.com/doview)로 응원해 주세요.

## 📄 라이선스

**DoView License**에 따라 무료 사용과 원본 그대로의 재배포를 허용합니다(상업적 이용 포함). 수정·역분석 등 제한을 포함한 전체 조건은 배포본의 `LICENSE-DoView.txt`를 확인해 주세요.

함께 배포되는 타사 구성요소에는 각각의 라이선스가 적용됩니다. 고지와 조건은 `NOTICE.txt`, `THIRD_PARTY_LICENSES.txt`, `licenses` 폴더에서 확인할 수 있습니다. 선택형 AI 구성요소의 조건은 위 AI 안내를 참고해 주세요.

---

<a id="english"></a>

## English

**DoView is a free image and document viewer** for webtoons, comics, photos, ebooks and text. Download **1.4.3 for Windows and Linux** or **1.4.0 for macOS** below.

### 📦 Download

| Platform | Version | Downloads |
| --- | --- | --- |
| Windows x64 | 1.4.3 | [Installer EXE](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-Setup-1.4.3.exe) · [Offline installer + WebView2](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-Setup-1.4.3-Offline-x64.exe) · [Portable ZIP](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView.v1.4.3.zip) |
| Windows x64 · Microsoft Store | 1.4.3.0 | [Get it from Microsoft Store](https://apps.microsoft.com/detail/9NCQ91P0RMMW) |
| Linux x86-64 | 1.4.3 | [DEB](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-1.4.3-linux-amd64.deb) · [AppImage](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-1.4.3-linux-x86_64.AppImage) · [Portable tar.gz](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/DoView-1.4.3-linux-x64.tar.gz) |
| macOS · Apple Silicon | 1.4.0 | [DMG](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-arm64.dmg) · [Portable ZIP](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-arm64.zip) |
| macOS · Intel | 1.4.0 | [DMG](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-x64.dmg) · [Portable ZIP](https://github.com/DoView1/DoView-release/releases/download/v1.4.0/DoView-1.4.0-mac-x64.zip) |

[Latest release](https://github.com/DoView1/DoView-release/releases/latest) · [1.4.3 release notes](https://github.com/DoView1/DoView-release/releases/tag/v1.4.3) · [SHA-256 checksums](https://github.com/DoView1/DoView-release/releases/download/v1.4.3/SHA256SUMS.txt)

Ordinary viewing requires no account or AI engine. The optional local AI engine is available on **Windows x64 only**. Microsoft Store package 1.4.3.0 contains app version 1.4.3.

The Windows installer from GitHub is unsigned. To verify the download, run `Get-FileHash .\DoView-Setup-1.4.3.exe` in PowerShell and compare the result with the SHA-256 checksums above.

### Installation and updates

- **Windows installer** · Run the EXE. Choose the offline installer to set up a PC without WebView2 or an internet connection. For the GitHub edition, download an update in Settings and restart the app. Update the Store edition through Microsoft Store.
- **Windows portable** · Extract the whole ZIP to a new folder and run the top-level `DoView.exe`. The adjacent `Data` folder holds settings and reading records. Versions 1.3.2 and later support in-app updates. For a manual update, close DoView and **preserve your existing `Data` folder**.
- **Linux** · Requires glibc 2.35 or later, GTK 3 and WebKitGTK 4.1 (`libwebkit2gtk-4.1-0` on Ubuntu). Install the DEB with your package manager or mark the AppImage executable before launching it. For a portable profile, extract the entire tar.gz and run `./doview`. AppImage uses your user profile. The tar.gz keeps data in the adjacent `Data` folder.
- **macOS** · Requires macOS 13.5 or later. Open the DMG for your processor and drag DoView into Applications. For a portable profile, extract the entire ZIP into a writable folder. Keep `doview-portable.json` next to the app and check that `Data` appears there after the first launch. **The Mac apps are ad hoc signed and lack Apple Developer ID signing and notarization. macOS may block the first launch.**
- **Linux and macOS updates** · Choose the download for your system in the table above. Mac users should use 1.4.0. When updating the portable edition, preserve your existing `Data` folder.

### ✨ Features

- **Open files and folders** · On Windows and Linux, use `Ctrl+O` to select a file, folder or archive in one dialog. In page mode, press Play for a slideshow.
- **Web images** · Double-click a tab or paste a public URL into the sidebar. Preview the list or start reading right away. A range like `/album/1~10` or `?page=1~3` can combine up to 20 documents.
- **Web library** · Collect image URLs in web folders, set titles and covers, check for new chapters or save works offline. Web features are available on Windows and Linux in 1.4.3.
- **URLs and privacy** · The app contacts sites and image hosts directly. Pages that require sign-in or scripts may not load. Saved URLs and queries can remain in plain text. Use public links without personal information.

- **Flexible reading** · Switch between page, continuous scroll and grid views. Read one or two pages at a time in either direction, scroll automatically or go full screen. **Fit entire image** is the default for new profiles. Your saved preferences carry over.
- **Documents and ebooks** · Open and search PDF, EPUB, DOCX and text. Switch between document and text views for PDFs, or between the original layout and reader view for EPUBs. Adjust fonts, size, line spacing, width and backgrounds in the text reader.
- **Library and reading progress** · Manage recent items, bookmarks, favorites and reading positions. Open multiple documents in tabs and return to where you left off.
- **Notes and annotations** · Add notes, highlights and drawings, and save or reopen `.doview` work files containing text and drawings.
- **Image tools** · Adjust brightness, contrast, saturation and sharpness. Rotate or zoom in on a picture and inspect its EXIF and IPTC metadata.
- **Read aloud** · Listen to text with available system voices. Voice and language availability depend on your OS and installed voices.
- **Appearance and controls** · Choose V2 or Classic design, White, Dark, Ivory or Black themes, and customize keyboard shortcuts. V2 is the default design.

### Supported files

| Type | Formats |
| --- | --- |
| Images | JPG/JPEG, PNG, GIF, WebP, BMP, AVIF, HEIC/HEIF, JXL, SVG, ICO/CUR, TIFF/TIF, APNG, PJPEG/PJP, DIB |
| Archives | ZIP/CBZ, 7Z/CB7, RAR/CBR, TAR/CBT, GZ, XZ, BZ2 |
| Documents and ebooks | PDF, EPUB, DOCX |
| Text | TXT, MD/Markdown, LOG, JSON/JSONL/NDJSON, CSV/TSV, YAML, TOML, INI, XML and more |
| DoView work files | `.doview` |

Open archives directly to read supported content inside. Files such as CSV and JSON are displayed as text. Document structure, fonts and protection can affect rendering compared with the original application.

**18 interface languages** are available. Choose from Korean, English, Japanese, Simplified and Traditional Chinese, German, Spanish, French, Italian, Russian, Thai, Arabic, Dutch, Brazilian Portuguese, Polish, Turkish, Indonesian and Vietnamese. Arabic includes translated text and partial right-to-left layout support.

### 🤖 Optional local AI — Windows x64

Download the local E4B Q4 engine or connect a compatible existing engine in **Settings → AI Services**. No API key or separate Python installation is required.

- **Image translation** · OCR recognizes English and Japanese text in images for translation. Interface languages and OCR source languages are separate capabilities.
- **Text AI** · Translate or summarize text and ask questions about document content.
- **Storage** — A fresh installation downloads about **11.28 GB** and requires about **11.55 GB** of free space. Updating an intact copy of the previous public engine downloads about **17.87 MB**. Leave additional room for saved translations and caches. Downloads can resume after cancellation or an app restart.
- **Engine location and acceleration** · Choose an engine folder in Settings. Use NTFS or exFAT for an external drive. Saved translations remain available after you remove the engine. On an 8 GB PC, a page can take one to two minutes to translate. If automatic acceleration has trouble, select CPU in AI settings.
- **Processing** · AI runs on your computer after installation. Availability and speed depend on RAM, GPU, drivers and other system resources. Recognition, translations and summaries can be inaccurate.

Ordinary viewing works without the AI engine. App and engine update checks and downloads use the internet.

[AI component terms](https://github.com/DoView1/DoView-ai-engine/blob/main/TERMS.md) · [Corresponding OCR source](https://github.com/DoView1/DoView-ai-engine/blob/main/SOURCES.md)

### ⌨️ Default shortcuts

These are the defaults for the public Windows and Linux builds. Customize them in the app's shortcut settings, or press `H` for help with the current view. Some shortcuts are inactive while typing in a text field.

| Key | Action |
| --- | --- |
| `Ctrl+O` / `Ctrl+Shift+O` | Open / Open folder only |
| `Ctrl+Tab` | Toggle sidebar |
| `L` | Toggle library |
| `B` | Toggle the current document's bookmark |
| `Space` / `Shift+Space` | Move forward / backward by scrolling or changing pages, depending on the view |
| `A` | Toggle auto-scroll |
| `←` / `→` | Decrease / increase auto-scroll speed |
| `I` | Toggle information panel |
| `D` | Switch between light and dark theme families |
| `F11` | Toggle fullscreen |
| `H` | Shortcut help |
| `Esc` | Leave fullscreen or Zen mode, or close an open auxiliary panel |

Some keys change their behavior with the current content.

| Key | Image view | Text reader |
| --- | --- | --- |
| `T` | Image translation panel (Windows x64) | Text AI tools (Windows x64) |
| `F` | Image filters | Text settings |
| `V` | Cycle view mode | Cycle text width |
| `R` | Rotate image | Cycle font |
| `+` / `-` / `0` | Zoom in / out / reset | Increase / decrease / reset font size |
| `Ctrl+F` | — | Search document text |
| `M` | — | Read-aloud panel |

Some actions differ in PDF, DOCX and EPUB document/publication views. For example, `R` changes the display mode in EPUB publication view, and `+`/`-` adjust zoom in document views. Check the in-app help for the full list and applicable views.

### 💬 Support, privacy and donations

Report bugs or suggest features through [GitHub Issues](https://github.com/DoView1/DoView-release/issues). Include your app version, OS, file type and steps to reproduce the problem. Do not post private documents or sensitive information in public issues.

[Privacy Policy](PRIVACY.md) · Privacy contact [yym0760@gmail.com](mailto:yym0760@gmail.com)

If DoView helps you, support it through [Donations](https://ctee.kr/place/doview) or [Buy Me a Coffee](https://buymeacoffee.com/doview).

### 📄 License

The **DoView License** permits free use and redistribution of the original, unmodified software, including commercial use. See `LICENSE-DoView.txt` in the distribution for the full terms, including restrictions on modification and reverse engineering.

Bundled third-party components retain their own licenses. See `NOTICE.txt`, `THIRD_PARTY_LICENSES.txt` and the `licenses` folder. Terms for optional AI components are linked in the AI section above.
