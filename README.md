# Personal Scoop Bucket (`scoop-sally-bucket`)

這是個人維護的 Windows Scoop Bucket（對應倉庫：`https://github.com/D9521/scoop-sally-bucket`），目前共收錄 **22 款軟體套件**：

1. **Sally** — 輕量、鍵盤優先的雙面板 Windows 檔案管理器。
2. **RPG Maker VX Ace RTP** — RPG Maker VX Ace 遊戲所需的官方 Runtime Package。
3. **CodexHost** — 跨桌面、Web 與行動裝置的統一編程 Agent 工作區。
4. **Geek Uninstaller** — 輕量免安裝的 Windows 軟體徹底反安裝工具。
5. **Pulse** — 現代化的 Windows 檔案管理器，強化瀏覽、搜尋與檔案整理體驗。
6. **LinguaGacha** — 支援漫畫、遊戲、音視訊與電子書的全能 AI 翻譯 Agent 工具。
7. **Locale Emulator** — Windows 區域與語言模擬器（常用於日文遊戲與非 Unicode 軟體）。
8. **Winhance** — Windows 系統最佳化、自訂與增強工具。
9. **LumenPDF** — 基於 C++20 與 MuPDF 打造的輕量快速 Windows PDF 閱讀與編輯器。
10. **Fushi** — 沉浸式語言學習套件（EPUB 閱讀、影片字幕查詞、有聲書同步與 Anki 挖礦）。
11. **LANraragi** — 開源漫畫／同人誌歸檔與閱讀伺服器（原生 Windows MSYS2 + Karen 介面版）。
12. **CopyBox** — 純 Rust 原生打造的 Windows 10/11 離線剪貼簿管理器與貼邊效率抽屜。
13. **MinerU** — OpenDataLab 推出的本地文件解析 CLI 工具（支援 PDF、掃描影像、Office、EPUB、HTML 等轉為 Markdown／JSON）。
14. **BaRenamer** — 基於 Rust + Slint 打造的輕量快速批量檔案重命名工具（仿 Blue Archive 介面風格）。
15. **FluxDL** — 基於 aria2 後端 + Rust + Slint 打造的極致輕量現代化桌面端下載管理器。
16. **Folio Flow** — 基於 Rust、PDFium 與 Iced 打造的輕量流暢 PDF 閱讀、向量標註與頁面編輯工具。
17. **Quiet (`quiet-md`)** — 基於 Rust + GPUI 打造的輕量高效能本地筆記與白板工具，內建 `quiet` CLI 支援與 AI Agent 協作。
18. **WinRAR 國際中文版 (`winrar-tw`)** — 經典全功能壓縮與解壓縮工具（官方繁體／國際中文版，支援 RAR／ZIP／7z 等格式）。
19. **rustyfiles** — 以 Rust + GPUI 原生打造的高速現代化 Windows 檔案管理器（支援多頁籤、雙面板、壓縮檔直開與空白鍵快速預覽）。
20. **DoujinVault** — 以 Rust + Slint 打造的免費離線 Windows 本地同人本／漫畫庫管理與閱讀軟體。
21. **SwiftView** — 以 Rust + Win32 + Direct2D 打造的極致輕量、毫秒秒開、零廣告 Windows 原生圖片與漫畫瀏覽器。
22. **哈Gemi (`ha-gemi` / DesktopGeminiGirl)** — 支援螢幕感知、語音對話與 Live2D／WebP 動態立繪的 Google Gemini AI 桌面寵物。

## 套件清單

| Manifest | 軟體 | 授權協議 | 安裝方式 | 版本與自動更新策略 |
|---|---|---|---|---|
| `bucket/sally.json` | Sally | `GPL-2.0-or-later` | 一般 per-user Scoop 安裝（x64 / x86 / ARM64） | GitHub Releases + 官方 `SHA256SUMS.txt` |
| `bucket/rpg-vx-ace-rtp.json` | RPG Maker VX Ace RTP | `Proprietary` | **必須 `--global` + 系統管理員權限** | 官方固定為 Ver. 1.00，無自動版本更新 |
| `bucket/codex-host.json` | CodexHost | `LGPL-3.0-only` | 一般 per-user（x64，Inno Setup 解壓） | GitHub Releases 自動檢查更新 |
| `bucket/geek-uninstaller.json` | Geek Uninstaller | `Freeware` | 一般 per-user（ZIP 免安裝） | 官網下載頁正則解析 + 固定 `geek.zip` |
| `bucket/pulse.json` | Pulse | `Apache-2.0` | 一般 per-user（x64，`pre_install` 解包 PPKM） | GitHub Releases 自動檢查更新 |
| `bucket/linguagacha.json` | LinguaGacha | `Unknown`（開源倉庫未宣告） | 一般 per-user（x64 ZIP，持久化 `userdata`、`log`） | GitHub Releases（`MANUAL_BUILD_v` Tag）自動檢查更新 |
| `bucket/locale-emulator.json` | Locale Emulator | `LGPL-3.0-only` | 一般 per-user（ZIP 免安裝） | GitHub Releases 自動檢查更新 |
| `bucket/winhance.json` | Winhance | `PolyForm-Shield-1.0.0` | 一般 per-user（x64，Inno Setup 解壓；執行需管理員權限） | GitHub Releases 自動檢查更新 |
| `bucket/lumenpdf.json` | LumenPDF | `AGPL-3.0-only` | 一般 per-user（x64 Portable ZIP） | GitHub Releases + 官方 `SHA256SUMS` |
| `bucket/fushi.json` | Fushi | `GPL-3.0-only` | 一般 per-user（x64，Inno Setup 解壓） | GitHub Releases 自動檢查更新 |
| `bucket/lanraragi.json` | LANraragi | `MIT` | 一般 per-user（x64 原生 Windows MSI 解壓） | GitHub Releases（`v.` Tag）自動檢查更新 |
| `bucket/copybox.json` | CopyBox | `MIT` | 一般 per-user（x64 Portable ZIP，持久化 `data` 與 `settings.json`） | GitHub Releases 自動檢查更新 |
| `bucket/mineru.json` | MinerU | `LicenseRef-MinerU-Open-Source-License` | 一般 per-user（依賴 `uv` 建立獨立 Python 虛擬環境，持久化 `home` 並設定 `MINERU_HOME`） | PyPI JSON API（Wheel 與官方 SHA-256 自動檢查更新） |
| `bucket/barenamer.json` | BaRenamer | `GPL-3.0-only` | 一般 per-user（x64 Portable ZIP，預設便攜模式並持久化 `data`） | GitHub Releases + 官方 `SHA256SUMS.txt` |
| `bucket/fluxdl.json` | FluxDL | `GPL-3.0-only` | 一般 per-user（x64 內含 `aria2c.exe` 綠色包，自動啟用便攜模式並持久化 `data`） | GitHub Releases 自動檢查更新 |
| `bucket/folio-flow.json` | Folio Flow | `MIT` | 一般 per-user（x64 Portable ZIP，含 `folio-flow` CLI 別名） | GitHub Releases + 官方 `.sha256` 校驗檔 |
| `bucket/quiet-md.json` | Quiet (`quiet-md`) | `MIT` | 一般 per-user（x64 Portable ZIP，預設便攜模式持久化 `data`，含 `quiet` CLI） | GitHub Releases + 官方 `.sha256` 校驗檔 |
| `bucket/winrar-tw.json` | WinRAR 國際中文版 (`winrar-tw`) | `Shareware` | **官方靜默安裝版（需系統管理員權限）**，持久化 `rarreg.key` 與 `Themes` | `rar.tw` 下載頁正則解析 + `win-rar.com` 官方安裝檔自動檢查更新 |
| `bucket/rustyfiles.json` | rustyfiles | `MIT` | 一般 per-user（x64 / ARM64 Portable ZIP，持久化 `data`） | GitHub Releases 自動檢查更新 |
| `bucket/doujinvault.json` | DoujinVault | `GPL-3.0-only` | 一般 per-user（x64 ZIP，由應用內 `%LOCALAPPDATA%\DoujinVault` 與 `data_dir.conf` 跨更新管理資料目錄） | GitHub Releases + 官方 `SHA256SUMS.txt` |
| `bucket/swiftview.json` | SwiftView | `MIT` | 一般 per-user（x64 單檔免安裝 ZIP） | GitHub Releases + 官方 `SHA256SUMS.txt` |
| `bucket/ha-gemi.json` | 哈Gemi (`ha-gemi`) | `GPL-3.0-only` | 一般 per-user（x64 ZIP，持久化 `config.json` 與 `data` 並設定 `HAGEMI_DATA_DIR`） | GitHub Releases 自動檢查更新 |

### 官方來源

- Sally：https://github.com/0xeb/sally （下載頁：https://get-sally.app/download/）
- RPG Maker VX Ace RTP：https://www.rpgmakerweb.com/run-time-package （EULA：https://www.rpgmakerweb.com/eula）
- CodexHost：https://github.com/BytePioneer-AI/codex-host
- Geek Uninstaller：https://geekuninstaller.com
- Pulse：https://github.com/jimmgreen/pulse
- LinguaGacha：https://github.com/neavo/LinguaGacha
- Locale Emulator：https://github.com/xupefei/Locale-Emulator
- Winhance：https://github.com/memstechtips/Winhance
- LumenPDF：https://github.com/jimmgreen/LumenPDF
- Fushi：https://github.com/hajisensai/Fushi
- LANraragi：https://github.com/Difegue/LANraragi
- CopyBox：https://github.com/1Than499/CopyBox
- MinerU：https://github.com/opendatalab/MinerU （PyPI：https://pypi.org/project/mineru/）
- BaRenamer：https://github.com/D9521/BaRenamer
- FluxDL：https://github.com/D9521/FluxDL
- Folio Flow：https://github.com/kelsoz/Folio-Flow （官網：https://kelsoz.github.io/Folio-Flow/）
- Quiet (`quiet-md`)：https://github.com/s1dashu/quiet-md （官網：https://quiet.md）
- WinRAR 國際中文版 (`winrar-tw`)：https://rar.tw/ （下載來源：`https://www.win-rar.com/fileadmin/winrar-versions/`）
- rustyfiles：https://github.com/gelenmedya/rustyfiles （官網：https://rustyfiles.com）
- DoujinVault：https://github.com/D9521/DoujinVault
- SwiftView：https://github.com/D9521/SwiftView
- 哈Gemi (`ha-gemi` / DesktopGeminiGirl)：https://github.com/LYW199911/DesktopGeminiGirl

## 快速加入 Bucket 與安裝

先安裝 Git（若尚未安裝）並加入本 Bucket：

```powershell
scoop install git
scoop bucket add sallybucket https://github.com/D9521/scoop-sally-bucket
```

安裝一般 per-user 套件（依需求選擇）：

```powershell
scoop install sallybucket/sally
scoop install sallybucket/codex-host
scoop install sallybucket/geek-uninstaller
scoop install sallybucket/pulse
scoop install sallybucket/linguagacha
scoop install sallybucket/locale-emulator
scoop install sallybucket/winhance
scoop install sallybucket/lumenpdf
scoop install sallybucket/fushi
scoop install sallybucket/lanraragi
scoop install sallybucket/copybox
scoop install sallybucket/mineru
scoop install sallybucket/barenamer
scoop install sallybucket/fluxdl
scoop install sallybucket/folio-flow
scoop install sallybucket/quiet-md
scoop install sallybucket/rustyfiles
scoop install sallybucket/doujinvault
scoop install sallybucket/swiftview
scoop install sallybucket/ha-gemi
```

安裝需要系統管理員權限的套件（`winrar-tw` 官方安裝版）：

```powershell
# 若尚未安裝 sudo，請先執行 scoop install sudo（或直接於系統管理員 PowerShell 中執行）
sudo scoop install sallybucket/winrar-tw
```

更新所有套件：

```powershell
scoop update
scoop update *
```

> **提示**：Inno Setup 與 PPKM 解包相關套件（`codex-host`、`winhance`、`fushi`、`pulse`）依賴 Scoop 常用解壓工具，建議先安裝 `scoop install 7zip innounp`。

## 各套件使用注意事項

### 1. Sally

Sally 內建更新檢查建議設定為 **Never**，避免 Scoop 和 Sally 內建更新器同時修改安裝目錄：

`Options → Configuration → General → Check for updates → Never`

Sally 使用者設定存放於：

```text
HKEY_CURRENT_USER\Software\Sally
```

建議使用 Sally 的 **Options → Export Configuration** 定期備份設定。

### 2. Pulse

- Pulse 官方自 `v1.0.58` 起不再提供獨立免安裝 ZIP。
- 本 Manifest 會下載官方 `PulseSetup-<version>.exe`，並在 `pre_install` 階段以 `7z` 與 PowerShell 直接解包其內建 `PPKM` 封裝至 Scoop 目錄，達成免安裝便攜使用且不寫入系統服務；如需啟用全盤索引服務（PulseIndex）等選用功能，可於 Pulse 內部設定中啟用。

### 3. LinguaGacha

- `bin` 已建立 `linguagacha`（對應 `app.exe`）與 `linguagacha-cli`（對應 `cli.exe`）指令別名，避免與系統其他通用名稱衝突。
- `userdata` 與 `log` 目錄已設定於 `persist` 中，後續 `scoop update linguagacha` 時會完整保留使用者的設定檔、API 金鑰、術語表、預設與紀錄。

### 4. Locale Emulator

- 為遵守不於安裝腳本自動寫入系統登錄檔的原則，安裝後請手動執行安裝目錄內的 `LEInstaller.exe` 一次，以註冊 Windows 檔案總管右鍵選單。
- 內建 `LEProc.exe` 與 `LEGUI.exe` 兩個指令入口，並建立「Locale Emulator」開始功能表捷徑。

### 5. Winhance

- 套件透過 `innosetup: true` 解壓出 `Winhance.exe`，不觸發系統安裝精靈。
- 由於 Winhance 涉及修改 Windows 系統設定與最佳化項目，執行時需要**系統管理員權限**。

### 6. LANraragi

- 官方 Release 已提供不依賴 WSL／Docker 的原生 Windows `LANraragi.msi`（內建 MSYS2 Perl、Redis 與 `Karen.exe` 系統匣 GUI）。
- 本 Manifest 透過 `extract_dir: "AppDataFolder\\LANraragi"` 解壓，並提供 `lanraragi` 指令別名與「LANraragi」開始功能表捷徑。
- `Karen.exe` 介面需要 **Windows App SDK Runtime（v2.4 以上）**；若啟動失敗，請至微軟官網下載安裝 [Windows App SDK Runtime](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads)。

### 7. CodexHost、Fushi、LumenPDF 與 Geek Uninstaller

- **CodexHost**：以 `innosetup: true` 解壓，提供 `bin\codexhost.exe` 與 `bin\codexhost-start.exe`，捷徑指向官方啟動器 `bin\codexhost-start.exe`。
- **Fushi**：以 `innosetup: true` 解壓，提供 `fushi.exe` 與 `fushi_cli.exe`（`{app}\data` 為 Flutter 唯讀應用資產，未納入 `persist` 以避免阻礙更新）。
- **LumenPDF**：使用官方 Windows x64 Portable ZIP，並於 `autoupdate` 同步驗證官方 `SHA256SUMS`。
- **Geek Uninstaller**：官方固定使用 `https://geekuninstaller.com/geek.zip`，`checkver` 透過正則表達式解析 `https://geekuninstaller.com/download` 取得最新版本號。

### 8. CopyBox

- 採用官方 Windows x64 綠色便攜壓縮包（純 Rust 原生零外部執行期依賴），提供 `CopyBox.exe` 指令入口與「CopyBox」開始功能表捷徑。
- 預設將剪貼簿資料庫（`clipboard.db`）與圖片（`images/`）持久化至 Scoop `persist\copybox\data`，並於更新／解除安裝前自動備份與還原 `settings.json`，避免升級版本時遺失歷史紀錄與偏好設定。
- 預設全域呼出快捷鍵為 `Alt + V`（或滑鼠移至螢幕邊緣自動喚出側邊欄）。

### 9. MinerU

- 本套件封裝的是 **MinerU CLI（`>=4.0`）**（非桌面 GUI 客戶端），依賴 Scoop 的 `uv`，會於 `$dir\venv` 自動建立獨立的 Python（`>=3.11,<3.15`）虛擬環境，並註冊 `mineru`、`mineru-kit`、`mineru-api`、`mineru-models-download`、`mineru-openai-server`、`mineru-router`、`mineru-webui` 等 7 個指令 Shims。
- 透過 `persist: "home"` 與 `env_set` 自動將使用者環境變數 `MINERU_HOME` 指向 `persist\mineru\home`，確保下載的本地模型、`config.yaml`、Doclib 資料庫與日誌在升級時完整保留且不佔用 C 槽空間。
- `pre_uninstall` 會在解除安裝或升級前自動呼叫 `mineru server stop` 以避免 Windows 檔案鎖定；日常更新前亦建議先確認本地背景服務已停止。

### 10. BaRenamer

- 採用官方 Windows x64 Portable ZIP（內含 `portable` 標記檔），提供 `BaRenamer.exe` 指令入口與「BaRenamer」開始功能表捷徑。
- 設定與批量改名撤銷紀錄預設持久化於 Scoop `persist\barenamer\data`，升級版本時完整保留；`autoupdate` 同步驗證官方 `SHA256SUMS.txt`。

### 11. FluxDL

- 採用官方 Windows x64 開箱即用壓縮包（內附 `aria2c.exe`），提供 `fluxdl.exe` 指令入口與「FluxDL」開始功能表捷徑（為避免與 Scoop `aria2` 套件衝突，不額外建立 `aria2c` Shim）。
- 安裝階段自動建立 `portable.txt` 啟用綠色便攜模式，並將 `aria2.conf`、`aria2.session` 與 `ui.ini` 持久化至 Scoop `persist\fluxdl\data`。

### 12. Folio Flow

- 採用官方 Windows x64 Portable ZIP（內含 `Folio Flow.exe` 與 `pdfium.dll`），提供 `folio-flow` 指令別名（支援 `--export-markdown` 等 CLI 功能）與「Folio Flow」開始功能表捷徑。
- `checkver` 支援標準版本與 `-build.x.y` 標籤格式，`autoupdate` 同步驗證官方 `.sha256` 校驗檔。

### 13. Quiet (`quiet-md`)

- 採用官方 Windows x64 Portable ZIP（內含 `quiet_md.exe`、`quiet.exe`、`vcruntime140.dll` 與 `portable.txt`），不啟用應用內自動更新，由 Scoop 統一維護升級。
- 提供 `quiet` CLI 指令（供終端與 AI Agent 讀寫筆記）、`quiet-md` GUI 啟動別名以及「Quiet」開始功能表捷徑。
- 設定、資料夾清單、日誌、快取與同步登入狀態持久化於 Scoop `persist\quiet-md\data`，實際筆記庫仍保留於使用者指定資料夾。

### 14. WinRAR 國際中文版 (`winrar-tw`)（官方靜默安裝版）

- **為何採用官方安裝版而非免安裝解壓版**：WinRAR 的 Windows 檔案總管右鍵選單（`RarExt.dll`）與副檔名關聯屬於系統級（`HKLM`）註冊；純免安裝解壓不會自動註冊系統整合，且手動註冊後在 Scoop 升級時易受 `explorer.exe` 鎖檔影響。因此本 Manifest 採用**官方安裝程式靜默安裝**（`/s /d$dir`）並於卸載時呼叫原廠 `Uninstall.exe /s`，完整支援右鍵選單、副檔名關聯與乾淨升級卸載。
- **需要系統管理員權限**：安裝、更新與解除安裝皆須使用系統管理員權限（建議安裝 `scoop install sudo`）：
  ```powershell
  sudo scoop install sallybucket/winrar-tw
  sudo scoop update winrar-tw
  sudo scoop uninstall winrar-tw
  ```
- **設定與授權檔保留**：本版不建立 `WinRar.ini`，使用者偏好設定直接儲存在原廠預設的 `HKCU\Software\WinRAR`；授權檔 `rarreg.key` 與自訂佈景主題 `Themes` 會持久化於 Scoop `persist\winrar-tw\`，升級時自動保留。
- **若曾安裝舊版免安裝 `winrar-tw`**：請先執行 `scoop uninstall winrar-tw`，確認移除後再執行 `scoop update && sudo scoop install sallybucket/winrar-tw`（若先前 `persist\winrar-tw` 內留有 `WinRar.ini`，可自行視需求備份或刪除）。

### 15. rustyfiles

- 採用官方 Windows x64 / ARM64 Portable ZIP（內含 `.portable` 標記檔），提供 `rustyfiles.exe` 指令入口與「rustyfiles」開始功能表捷徑。
- 設定資料持久化至 Scoop `persist\rustyfiles\data`，升級版本時完整保留；若曾於設定中啟用「取代預設檔案總管」或「開啟／儲存對話框」，建議於解除安裝前先在設定中關閉該選項。

### 16. DoujinVault

- 採用官方 Windows x64 ZIP，提供 `doujinvault.exe` 指令入口與「DoujinVault」開始功能表捷徑，`autoupdate` 同步驗證官方 `SHA256SUMS.txt`。
- **跨 Scoop 更新資料目錄管理（v1.2.0+）**：本 Manifest 不再建立 `portable` 標記檔或 `data` 目錄符號連結，避免鎖定便攜隔離模式而阻擋應用內自訂資料目錄功能。
  - 預設資料目錄位於 `%LOCALAPPDATA%\DoujinVault`，與 Scoop 版本目錄（`apps\doujinvault\<version>\`）完全分離，升級時不會遺失資料。
  - 可於應用內「**偏好設定 → 書庫與掃描 → 資料目錄與診斷日誌**」自由指定任意磁碟資料夾並一鍵安全遷移（指標保存在 `%LOCALAPPDATA%\DoujinVault\data_dir.conf`，跨 Scoop 更新持續生效，亦可隨時點「恢復預設」切回系統預設目錄）。
  - 若原先由舊版 Scoop Manifest 將資料庫存放於 `persist\doujinvault\data`（且尚未建立 `data_dir.conf` 或系統預設庫），升級安裝時 `post_install` 會自動將該路徑寫入 `data_dir.conf` 無損銜接。
- 如需啟用選配 `.pdf` 漫畫閱讀支援，可自行將 Windows x64 `pdfium.dll` 放置於 `doujinvault.exe` 同層目錄。

### 17. SwiftView

- 採用官方 Windows x64 ZIP（單一原生執行檔 `swiftview.exe`，零外部執行期依賴），提供 `swiftview.exe` 指令入口與「SwiftView」開始功能表捷徑。
- 設定檔儲存於 `%LOCALAPPDATA%\SwiftView\config.toml`（升級時不受影響）；`autoupdate` 同步驗證官方 `SHA256SUMS.txt`。
- 內建免解壓直讀 ZIP／CBZ／7Z／CB7；如需 RAR／CBR 壓縮檔直讀支援，可將 `UnRAR64.dll` 放置於 `swiftview.exe` 同層目錄。

### 18. 哈Gemi (`ha-gemi` / DesktopGeminiGirl)

- 採用官方 Windows x64 ZIP（`extract_dir: "Ha-Gemi"`），提供 `Ha-Gemi.exe`、`Ha-Gemi-Dynamic.exe` 指令入口與「Ha-Gemi」開始功能表捷徑。
- 透過 `persist` 與 `env_set` 自動持久化 `config.json` 並將使用者環境變數 `HAGEMI_DATA_DIR` 指向 `persist\ha-gemi\data`，確保升級版本時 API 設定、記憶（`memory.json`）、活動紀錄（`activity.db`）、計時器與 Token 統計資料完整保留。
- 支援 Google Antigravity 免 Key 訂閱通道、Google AI Studio、Vertex AI 與 OpenAI 相容介面；建議由 Scoop 統一升級維護。

## 安裝 RPG Maker VX Ace RTP（重要）

RTP 與一般 Scoop 套件不同。官方 `Setup.exe` 會把 runtime 安裝到共用的 Program Files (x86) 位置，並註冊系統級資訊；因此本 Manifest **會拒絕一般 per-user 安裝**，要求使用 Scoop global install。

### 1. 確認尚未手動安裝 RTP

預設安裝路徑：

```text
C:\Program Files (x86)\Common Files\Enterbrain\RGSS3\RPGVXAce\
```

如果這個目錄已有 `unins000.exe`，代表 RTP 可能已經安裝。此時不要重複安裝；可以繼續使用既有版本，或先透過 Windows 已安裝應用程式／原廠卸載程式移除，再改由 Scoop 管理。

### 2. 使用管理員權限安裝

先安裝 Scoop 的 `sudo` 輔助工具（若尚未安裝）：

```powershell
scoop install sudo
```

然後執行：

```powershell
sudo scoop install sallybucket/rpg-vx-ace-rtp --global
```

也可以在已提升權限的 PowerShell 中執行 global install：

```powershell
scoop install sallybucket/rpg-vx-ace-rtp --global
```

安裝器使用 Inno Setup 靜默參數：

```text
/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-
```

安裝後，原始 ZIP 解壓檔會從 Scoop 版本目錄清理，只保留管理標記。RTP 真正的 runtime 檔案位於廠商安裝路徑。

### 3. 更新與卸載

RTP 官方頁目前標示 Ver. 1.00，沒有像 GitHub Releases 那樣的版本 API。若官方日後更新檔案，需重新執行：

```powershell
.\scripts\Initialize-RtpManifest.ps1
.\scripts\Test-Bucket.ps1
```

如果官方仍使用相同的 1.00 版本號但替換了 ZIP，應人工審查 hash 變化，並在 Manifest 中提高內部 package revision（例如 `1.00-2`），再提交。

透過 Scoop global install 的卸載命令：

```powershell
sudo scoop uninstall rpg-vx-ace-rtp --global
```

Manifest 會呼叫官方 `unins000.exe /SILENT`。不要直接刪除 `C:\Program Files (x86)\Common Files\Enterbrain\RGSS3\RPGVXAce`，否則可能留下註冊資訊或破壞卸載紀錄。

### 4. RTP 授權注意事項

官方 EULA 對 RTP 的使用範圍有明確限制，包括：

- 授權是免費、非專屬、不可轉讓的。
- RTP 的授權用途限定為遊玩由完成註冊程序的 RPG Maker VX Ace 使用者製作及發行的遊戲。
- 未經書面同意，不得出售、分發、轉讓、出租、再授權或以其他方式轉移 RTP 軟體及其資料。

本 Bucket 只提供官方下載連結和安裝自動化，不會將 RTP ZIP、音樂、圖片或 DLL 重新上傳到 GitHub。使用者仍應閱讀並遵守官方 EULA。

## 本地維護與校驗腳本

本專案不猜測或虛構任何下載檔案的 SHA-256 雜湊值。維護或新增 Manifest 時可使用以下腳本驗證：

```powershell
Set-ExecutionPolicy -Scope Process Bypass

# 更新 Sally Manifest（讀取官方 SHA256SUMS.txt）
.\scripts\Update-SallyManifest.ps1

# 初始化或重算 RTP Manifest SHA-256
.\scripts\Initialize-RtpManifest.ps1

# 檢查 Bucket 內所有 Manifest
.\scripts\Test-Bucket.ps1
```

也可直接使用 Scoop 官方輔助腳本針對個別套件進行檢查與格式化：

```powershell
$scoopBin = "$(scoop prefix scoop)\bin"
& "$scoopBin\checkver.ps1" * -Dir bucket
& "$scoopBin\checkhashes.ps1" <app-name> -Dir bucket
& "$scoopBin\formatjson.ps1" <app-name> -Dir bucket
```

## 專案結構

```text
scoop-sally-bucket/
├─ .github/
│  └─ workflows/
│     ├─ ci.yml
│     └─ excavator.yml
├─ bin/
│  └─ auto-pr.ps1
├─ bucket/
│  ├─ barenamer.json
│  ├─ codex-host.json
│  ├─ copybox.json
│  ├─ doujinvault.json
│  ├─ fluxdl.json
│  ├─ folio-flow.json
│  ├─ fushi.json
│  ├─ geek-uninstaller.json
│  ├─ ha-gemi.json
│  ├─ lanraragi.json
│  ├─ linguagacha.json
│  ├─ locale-emulator.json
│  ├─ lumenpdf.json
│  ├─ mineru.json
│  ├─ pulse.json
│  ├─ quiet-md.json
│  ├─ rpg-vx-ace-rtp.json
│  ├─ rustyfiles.json
│  ├─ sally.json
│  ├─ swiftview.json
│  ├─ winhance.json
│  └─ winrar-tw.json
├─ scripts/
│  ├─ Update-SallyManifest.ps1
│  ├─ Initialize-RtpManifest.ps1
│  └─ Test-Bucket.ps1
├─ .gitattributes
├─ .gitignore
├─ LICENSE
└─ README.md
```

## 自動更新與 CI

- `.github/workflows/ci.yml`：在 push 與 PR 時自動驗證 Bucket 內的 Manifest 結構與格式。
- `.github/workflows/excavator.yml`：每三小時執行 Scoop 官方自動維護工作流程：
  - 除 `rpg-vx-ace-rtp` 固定為 Ver. 1.00（不設 `checkver`／`autoupdate`）外，其餘 21 款套件皆已配置 `checkver` 與 `autoupdate`，可自動追蹤上游新版本並更新 URL 與 SHA-256。
  - 若需要即時更新，也可在 GitHub Actions 頁面手動觸發 **Excavator → Run workflow**。

## 安全原則

- 所有套件均直接從各自上游官方 GitHub Releases 或官方 HTTPS 網站下載，本倉庫不重新打包或託管任何第三方二進位檔案。
- 所有 Manifest 的 SHA-256 皆經由官方校驗清單或實際下載原檔計算驗證，不接受空白或捏造的雜湊值。
- Manifest、`pre_install`／`post_install` PowerShell hooks 與 GitHub Actions 均具有程式碼執行能力，更新時應審查變更差異與來源。

## 參考資料

- Scoop App Manifests：https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests
- Scoop Global Installs：https://github.com/ScoopInstaller/Scoop/wiki/Global-Installs
- Scoop App Manifest Autoupdate：https://github.com/ScoopInstaller/Scoop/wiki/App-Manifest-Autoupdate
