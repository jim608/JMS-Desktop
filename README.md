# JMS Windows 桌面版

繁體中文 · [English](README.en.md)

JMS 是 Windows x64 的 Jellyfin 播放器。連上自己的 Jellyfin 伺服器，就能搜尋媒體庫、播放影片、切換音軌與字幕。連結 Seerr 或 Jellyseerr 後，也能在同一個介面點片、追蹤申請與回報問題。

## 下載與安裝

| 版本 | 適合誰 |
| --- | --- |
| [下載穩定版][stable] | 一般使用。GitHub 的 Latest 頁面會開啟最新穩定版。 |
| [下載 .86 測試版][preview] | 想試用年度回顧與追番週表。其他測試版見[所有版本][releases]。 |

1. 在版本頁展開 **Assets**，下載檔名以 `-x64-setup.exe` 結尾的安裝程式及同頁的 `SHA256SUMS.txt`。穩定版 `.58+67` 與測試版 `.86+97` 均提供 Setup，系統需求為 Windows x64、組建 17763 或更新版本。部分舊版另有 Portable ZIP。
2. 安裝檔未簽章，Windows SmartScreen 可能提示無法辨識發行者。在下載目錄開啟 PowerShell，執行下方指令，將安裝檔的雜湊值與清單中同檔名的 SHA-256 比對，相符後再執行安裝程式。
3. 開啟 JMS，輸入 Jellyfin 伺服器網址，再用該伺服器的帳號登入。

```powershell
Get-FileHash .\JMS-Windows-*-x64-setup.exe -Algorithm SHA256
```

已安裝 JMS 的使用者可到 **設定 → 關於 → 檢查更新**。想接收預發行版時，先開啟 **接收測試版**。預設只會通知你有更新。

JMS 只檢查最近 20 筆發布。如果沒有開啟「接收測試版」，可能會看到此頻道沒有版本。仍可到[穩定版下載頁][stable]取得 .58+67。

## .86 測試版

開啟觀看統計時，JMS 會依 Jellyfin 的最後播放日期，把每個項目的片長或播放進度計入對應年度一次。這是估計時數，裝置上的實際計時會另外列出。你可以把 2026 年度回顧存成圖片，圖片不含片名、類型或帳號。

追番週表可按日或整週瀏覽，播出時間以 Jellyfin 提供的資料為準。播放時，橫向控制列下方的遮罩會逐漸淡出，章節清單也能捲動到最後一項。

在「設定 → 播放器」開啟環境光，光暈就會自動跟著影片變化，不必設定更新秒數。你仍可調整強度與擴散範圍，也可關閉「上下環境光」，只保留左右光暈。

如果伺服器沒有提供片頭標記，JMS 會根據「片頭」、OP 或 Opening 等章節名稱及下一章的開始時間顯示提示。選「跳過片頭」就能直接進入正片，選「繼續觀看」會收起提示。由章節辨識出的片頭一律由你決定是否跳過。

### 其他播放功能

在播放選單新增場景書籤，即可加上備註並跳回該段。書籤和裝置效能設定保存在本機。

在各台裝置分別開啟「跨裝置同步」後，JMS 會透過 Jellyfin 同步追番、重看進度與已啟用的影集選軌偏好。此功能預設關閉。

在影集詳情按鈴鐺即可追蹤新集。字幕不同步時，可在「字幕偏移」選擇剛聽到的台詞來校時，需能線上取得文字字幕。你也可以在播放器設定中開啟依影集記住音軌與字幕。

開啟「自動檢查更新」後，可以在「設定 → 關於」另行開啟**自動下載更新**。JMS 會在前景閒置時透過 Wi-Fi 或有線網路下載並核對安裝檔。開始播放、加入「一起看」或切換到其他應用程式時會中斷自動下載。安裝前仍會詢問。

使用計量型 Wi-Fi 時建議維持預設關閉。自動下載不會切換你選擇的更新頻道。

## 診斷回報

在「設定 → 關於」啟用基本回報後，可另行開啟**進階診斷**，協助找出介面卡頓、播放緩衝、掉幀及「一起看」的同步與重連問題。請先確認管理員已更新診斷接收服務。

升級時不會自動開啟進階診斷。回報不含帳號、片名、房號或裝置識別碼。可隨時切回基本回報或關閉回報。切換帳號或接收端後須重新同意。

## 跨裝置播放

- **遠端播放**　在電腦的「遠端遙控」打開「接受此帳號的遙控」，讓 JMS 保持在前景。在手機上登入同一帳號，從電影或單集詳情選擇「在其他裝置播放」，就能在電腦開播並用手機控制進度。
- **一起看**　從首頁選片建房，或從房間清單和六位房號加入。房主可以換片或播放下一集。房間面板會顯示本機與房間的時間差。

## 常用功能

- **重新觀看**　從影集或季的詳情頁開始重看，已看過的下一集也會出現在「接著看」。原本的已看紀錄會保留。進度依裝置、伺服器與帳號分開保存。
- **點片**　登入 JMS 後會自動連線到已驗證的 Seerr。若連線過期且無法自動恢復，請先確認伺服器，再依提示重新登入。
- **操作**　新版首頁、詳情頁和播放器保留鍵盤操作。可從「設定」或「更多」開啟使用教學，在「關於」回報問題。

## 播放與字幕

播放時可切換音軌、微調字幕時間，也可開啟環境光或睡眠計時器。MPV 播放器可為主字幕和次字幕分別儲存時間偏移。下次同一帳號播放同一版本的影片、選到同一條字幕軌時，就會套用該軌的設定。

![JMS .44 Web 版在桌面寬度下的媒體庫首頁][home]

這是 .44 版搭配示範媒體的舊版畫面。出處與其他畫面見[截圖說明][gallery]。

## 原始碼與授權

本倉庫保存 Windows 發行紀錄。要取得某一版的完整 App 原始碼，請下載同一版 **Assets** 中的 `JMS-Windows-…-source.zip`。GitHub 自動產生的 **Source code** 壓縮包是此發布倉庫的快照。各版原生依賴的授權與來源材料也附在同一頁。

JMS 源自 [Fladder][upstream]，採用 [GPLv3][license]，獨立維護版本與更新頻道。共用 App 原始碼與 Android 版本在 [JMS-Android][app]，Linux 版本在 [JMS-Linux][linux]。

[stable]: https://github.com/jim608/JMS-Desktop/releases/latest
[releases]: https://github.com/jim608/JMS-Desktop/releases
[preview]: https://github.com/jim608/JMS-Desktop/releases/tag/v0.12.1-jms.86%2B97
[app]: https://github.com/jim608/JMS-Android/tree/jms
[linux]: https://github.com/jim608/JMS-Linux
[upstream]: https://github.com/DonutWare/Fladder
[license]: https://github.com/jim608/JMS-Android/blob/jms/LICENSE
[home]: https://raw.githubusercontent.com/jim608/JMS-Android/5a26ee3e80b05a6b49b13e3f34baf8c650b294fd/docs/images/jms-desktop-home.png
[gallery]: https://github.com/jim608/JMS-Android/blob/5a26ee3e80b05a6b49b13e3f34baf8c650b294fd/docs/images/README.md
