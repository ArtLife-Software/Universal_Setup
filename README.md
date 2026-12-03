# 🛠️ Universal Setup

![OS](https://img.shields.io/badge/OS-Windows-blue?style=flat-square&logo=windows)
![Language](https://img.shields.io/badge/Language-AutoHotkey_v2-green?style=flat-square&logo=autohotkey)
![Locale](https://img.shields.io/badge/Locale-多國語言_(20)-orange?style=flat-square)
![License](https://img.shields.io/badge/License-PolyForm--NC_1.0.0-red?style=flat-square)
![Latest Release](https://img.shields.io/github/v/release/ArtLife-Software/Universal_Setup?style=flat-square&color=blue)
![Downloads](https://img.shields.io/github/downloads/ArtLife-Software/Universal_Setup/total?style=flat-square&logo=github)

**Universal Setup** 是一個基於 AutoHotkey v2 開發的通用型軟體安裝程式框架。透過簡單的 `.ini` 配置文件，開發者可以快速建立具備授權協議檢查、自定義路徑、組件分組安裝、右鍵選單註冊以及高權限自動啟動功能的專業安裝包。

## 核心特色

  * **權限管理**：自動請求系統管理員權限，確保寫入 `Program Files` 與系統註冊表無誤。
  * **多樣化安裝模式**：
    * **一般模式**：自動掃描 Files 資料夾並安裝所有內容。
    * **群組模式**：自定義組件清單（可選、必選、單選或複選），組別數量不限。
  * **彈性安裝路徑**：可預設安裝路徑（支援 `%ProgramFiles%` 等環境變數），也可鎖定路徑不讓使用者修改。
  * **授權頁可選**：指定授權檔就顯示授權協議頁，不指定就直接進入安裝設定。
  * **系統整合**：支持建立桌面/開始功能表捷徑、註冊 Windows 右鍵選單（支援檔案、資料夾、磁碟機等多種標的）。
  * **高權限啟動**：透過 Windows 工作排程器 (schtasks) 實現開機後自動以管理員權限執行程式。
  * **完全卸載**：安裝時動態生成卸載資訊，確保 `Uninstaller.exe` 能精準移除所有產生的資源。
  * **多國語言**：安裝介面支援 20 種語言並自動偵測；組件名稱、捷徑名稱、授權協議也能依語言提供不同版本。

-----

## 📂 檔案架構與使用方式

在使用本框架前，請確保你的目錄結構如下：

```text
.
├── Setup.exe                  # 主安裝程式（Universal_Setup 編譯後的 AHK 腳本，檔名可自訂）
├── Uninstaller.exe            # 卸載程式（檔名必須是 Uninstaller.exe）
├── Setup_License.txt          # 顯示於「關於」視窗的授權說明（英文）
├── Setup_License_zh.txt       # 　└ 正體中文版（可選，其他語言同理）
├── Setup_License_zh-cn.txt    # 　└ 簡體中文版（可選）
├── Language/                  # 安裝介面的各國語言檔（UTF-8）
│   └── zh.ini、zh-cn.ini、en.ini、ja.ini…
├── Config/
│   ├── Install.ini            # 核心設定檔 (定義安裝邏輯)
│   ├── Install_zh.ini         # 　└ 正體中文顯示文字（可選，其他語言同理）
│   ├── License.txt            # 顯示於安裝介面的授權條款（由 LicenseFile 指定）
│   ├── License_zh.txt         # 　└ 正體中文版（可選）
│   └── [GroupFiles].txt       # 若開啟群組模式，用於定義各組件的檔案清單
└── Files/
    └── [YourAppFiles]         # 存放所有要安裝到目標電腦的原始檔案路徑
```

### 使用步驟：

1.  將你的應用程式檔案放入 `Files` 資料夾（支援子資料夾結構）。
2.  編輯 `Config\Install.ini` 調整安裝邏輯。
3.  需要授權頁時，準備 `Config\License.txt` 並在 `Install.ini` 寫上 `LicenseFile=License.txt`。
4.  需要多國語言時，加入 `Install_<語系代碼>.ini`、`License_<語系代碼>.txt`（見下方〈多國語言〉）。
5.  將全體檔案打包後發佈。

-----

## 🛠 詳細配置指南 (Install.ini)

`Install.ini` 採用的格式為標準 Windows INI 結構（**編碼須為 UTF-16 LE**），多個檔案或名稱請以 `逗號 (,)` 分隔。以 `;` 開頭的行為註解。

### 1\. [Info] - 軟體基本資訊

| 欄位名稱 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `AppName` | UnknownApp | 軟體名稱（用於預設安裝目錄名、開始功能表資料夾名） |
| `DisplayName` | （同 AppName） | 安裝視窗標題與訊息中顯示的名稱，可依語言翻譯 |
| `LicenseFile` | （空白） | `Config` 資料夾內的授權檔名；**留空則不顯示授權頁** |
| `InstallDir` | `%ProgramFiles%\<AppName>` | 預設安裝路徑，可使用環境變數 |
| `InstallDirEditable` | 1 | 1=使用者可修改安裝路徑，0=鎖定（隱藏「瀏覽...」按鈕） |
| `DesktopShortcutDefault` | 1 | 是否預設勾選「建立桌面捷徑」 (1=是, 0=否) |
| `StartMenuShortcutDefault`| 1 | 是否預設勾選「建立開始功能表捷徑」 |
| `AutoRunDefault` | 0 | 是否預設勾選「開機時啟動」 |
| `NowRunDefault` | 0 | 安裝完成後是否預設勾選「立即啟動程式」 |

**`InstallDir` 常用的環境變數：**

| 寫法 | 實際位置（一般情況） |
| :--- | :--- |
| `%ProgramFiles%` | `C:\Program Files` |
| `%ProgramData%` | `C:\ProgramData` |
| `%LocalAppData%` | `C:\Users\<使用者>\AppData\Local` |
| `%SystemDrive%` | `C:` |

*範例：* `InstallDir=%ProgramFiles%\ArtLife Software\MyApp`

### 2\. [StartMenuShortcuts] & [DesktopShortcuts] - 捷徑定義

  * **`FileList`**: 欲建立捷徑的目標檔案路徑（相對於安裝後的根目錄）。
  * **`ShortcutList`**: 捷徑的顯示名稱。若省略，則使用原檔名。可依語言翻譯。
  * *範例：* `StartMenuFileList=App.exe,Docs\Manual.pdf`
  * 開始功能表中會自動加上「解除安裝 <軟體名稱>」捷徑（名稱依安裝時的語言）。

### 3\. [Run] - 啟動與排程

  * **`RunFileList`**: 啟動目標（相對於安裝後的根目錄）。
  * **`ScheduleList`**: 註冊於 Windows 工作排程器中的 Task 名稱（建議使用英數與底線，不需翻譯）。
  * *註：* 此功能會自動建立 `onlogon` 觸發器並以 `Highest` 層級執行。

### 4\. [ContextMenu] - 系統右鍵選單

讓你的程式整合進 Windows 檔案總管的右鍵選單。

  * **`Enable`**: 總開關 (1=開啟, 0=關閉)。
  * **`ContextMenuFileList`**: 點擊選單時要執行的程式。
  * **`ContextMenuList`**: 選單上顯示的文字（例如：`使用 XXX 開啟`），可依語言翻譯。
  * **對象過濾 (1=顯示, 0=隱藏)**:
      * `ForFileList`: 出現在一般「檔案」右鍵。
      * `ForDirectoryList`: 出現在「資料夾」圖示右鍵。
      * `ForDriveList`: 出現在「磁碟機」圖示右鍵。
      * `ForBackgroundList`: 出現在資料夾空白處的背景選單。

### 5\. [SetupGroup] - 進階組件安裝

當安裝包包含多個選購或必選組件時使用。組別數量不限，以下各清單**依順序**對應 `GroupFileList`。

  * **`GroupEnable`**: 啟用群組模式 (1=開啟，將忽略 `Files` 全掃描)。
  * **`GroupMultiSelect`**: 1 為多選模式；0 為單選模式。
  * **`GroupFileList`**: 指定 `Config` 資料夾下的 `.txt` 檔案清單（建議使用英數檔名，例如 `Core.txt`）。
  * **`GroupNameList`**: 安裝界面上顯示的組件名稱，可依語言翻譯；省略時使用 txt 檔名。
  * **`GroupHelpList`**: 安裝界面上顯示的組件說明，可依語言翻譯。
  * **`GroupRequiredList`**: 1 為「必要組件」，使用者無法取消勾選。

*範例（四個組別）：*

```ini
[SetupGroup]
GroupEnable=1
GroupMultiSelect=1
GroupFileList=Core.txt,Plugins.txt,Templates.txt,Samples.txt
GroupNameList=核心程式,外掛模組,範本,範例檔
GroupHelpList=主程式與必要元件,擴充功能,常用範本,教學用範例
GroupRequiredList=1,0,0,0
```

清單長度不足時會自動補預設值：名稱用 txt 檔名、說明留空、視為非必要組件。

-----

## 📂 組件檔案清單規範 (`Config\*.txt`)

若開啟群組模式，對應的 `.txt` 檔案內容格式如下（**UTF-16 LE** 編碼），每行一個相對於 `Files` 資料夾的路徑：

```text
MainApp.exe
Data\Setting.json
Resources\Logo.png
```

安裝程式會自動讀取每一行路徑，並在安裝目標路徑建立相同的子目錄結構。

-----

## 🌐 多國語言

### 安裝介面

正體中文 · 简体中文 · 日本語 · 한국어 · Bahasa Indonesia · Filipino · Tiếng Việt · ไทย · Bahasa Melayu · हिन्दी · Türkçe · English · Español · Français · Русский · Português (Brasil) · Deutsch · Italiano · Polski · Українська

  * 每次啟動都依 **Windows 顯示語言** 自動選擇。
  * 偵測不到對應的語言檔時，會先跳出「選擇語言」視窗讓使用者挑選。
  * 安裝過程中可從系統匣選單隨時切換語言，畫面立即更新（已勾選的項目、路徑都會保留）。
  * 介面文字放在 `Language\<語系代碼>.ini`（**UTF-8**），可自行新增或修改翻譯。
  * 新增語言時，檔名用 Windows 的語言標籤即可被自動偵測：一般語言用前段（荷蘭文 `nl-NL` → `nl.ini`），地區版本可用完整標籤（墨西哥西班牙文 `es-MX` → `es-mx.ini`）。有完整標籤的檔案會優先使用，沒有就退回前段。新代碼同樣適用 `Install_<代碼>.ini`、`License_<代碼>.txt`、`Setup_License_<代碼>.txt`。

### 安裝包內容（打包者提供）

| 檔案 | 用途 | 找不到時 |
| :--- | :--- | :--- |
| `Config\Install_<代碼>.ini` | 翻譯顯示文字 | 使用 `Install.ini` |
| `Config\<授權檔名>_<代碼>.txt` | 翻譯授權協議（例如 `License_zh.txt`） | 使用 `LicenseFile` 指定的檔案 |
| `Setup_License_<代碼>.txt` | 翻譯「關於」視窗的授權說明 | 使用 `Setup_License.txt` |

`Install_<代碼>.ini` 只需要寫要翻譯的欄位，沒寫的一律沿用 `Install.ini`（**編碼同樣為 UTF-16 LE**）：

```ini
[Info]
DisplayName=程式名稱

[SetupGroup]
GroupNameList=基本組件,進階組件
GroupHelpList=使用基本功能,使用進階功能

[DesktopShortcuts]
DesktopShortcutList=捷徑名稱1,捷徑名稱2

[StartMenuShortcuts]
StartMenuShortcutList=捷徑名稱1,捷徑名稱2

[ContextMenu]
ContextMenuList=右鍵功能表名稱1,右鍵功能表名稱2
```

> `AppName`（安裝資料夾名稱）、`InstallDir`、`ScheduleList` 不會依語言改變。

### 語系代碼

| 代碼 | 語言 | 代碼 | 語言 |
| :--- | :--- | :--- | :--- |
| `zh` | 正體中文 | `tr` | Türkçe |
| `zh-cn` | 简体中文 | `en` | English |
| `ja` | 日本語 | `es` | Español |
| `ko` | 한국어 | `fr` | Français |
| `id` | Bahasa Indonesia | `ru` | Русский |
| `fil` | Filipino | `pt-br` | Português (Brasil) |
| `vi` | Tiếng Việt | `de` | Deutsch |
| `th` | ไทย | `it` | Italiano |
| `ms` | Bahasa Melayu | `pl` | Polski |
| `hi` | हिन्दी | `uk` | Українська |

以上為內建的 20 種語言；自行新增的語言代碼即為 `Language` 資料夾中的檔名（不含 `.ini`）。

-----

## 🖥️ 系統匣選單

安裝程式執行時，系統匣（工作列通知區）圖示的右鍵選單提供：

  * **贊助 / 支持開發**：開啟 [Ko-fi](https://ko-fi.com/artlifesoftware) 頁面。
  * **分享 Universal Setup**：一鍵複製介紹文字與下載連結。
  * **檢查更新**：手動查詢 GitHub 上是否有新版本。
  * **語言**：切換安裝介面語言。
  * **使用說明**／**關於**：操作說明與版本、授權資訊。
  * **結束**：取消安裝並關閉程式。

-----

## 🗑️ 解除安裝

使用者可從開始功能表的「解除安裝」捷徑，或執行安裝資料夾中的 `Uninstaller.exe`。卸載程式會依 `uninstall_info.ini` 的紀錄依序移除：

1.  工作排程器中的開機啟動排程
2.  開始功能表資料夾
3.  桌面捷徑
4.  右鍵選單註冊表項
5.  整個安裝資料夾

卸載時的訊息會沿用**安裝時選擇的語言**。

-----

## ⚠️ 注意事項

  * **編碼**：`Install.ini`、`Install_<代碼>.ini`、組件清單 `.txt` 須為 **UTF-16 LE**；`Language\*.ini` 為 **UTF-8**；授權檔 UTF-16 LE 或含 BOM 的 UTF-8 皆可。
  * **編譯**：請以 64 位元編譯，否則 `%ProgramFiles%` 會指向 `Program Files (x86)`。
  * **從 2.1.0 升級**：授權頁改由 `LicenseFile` 指定，舊的安裝包請在 `[Info]` 補上 `LicenseFile=License.txt`，否則不會顯示授權頁。

-----

## 開發資訊

  * **設計開發**：**林彥丞 (ArtLife Software)**
  * **開發語言**：AutoHotkey v2.0
  * **聯絡信箱**：[lin.yancheng@outlook.com](mailto:lin.yancheng@outlook.com)
  * **社群支援**：[O & C VBA研究社](https://www.facebook.com/groups/vba.club)
  * **支持開發**：[Ko-fi](https://ko-fi.com/artlifesoftware)

## 授權協議

本專案採用 [**PolyForm Noncommercial License 1.0.0**](https://polyformproject.org/licenses/noncommercial/1.0.0) 授權發佈。非商業用途可免費使用，商業用途請與作者聯繫。中文授權檔為參考譯本，法律效力以英文原文為準。
