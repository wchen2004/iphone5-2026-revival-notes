# 2026 復活 14 年前的卡鎖 iPhone 5：純 Windows 技術實錄

**繁體中文** | [English](README.en.md)

> 一份關於 2013 年出廠、帶有 Sprint 電信卡鎖的 16GB **iPhone 5 (`iPhone5,2`)** 復活紀錄。
> 全程僅使用 **Windows 電腦**（不依賴 macOS 或 Linux），完成 **iOS 10.3.4 繞過電信卡鎖與永久完美越獄**、**CoolBooter iOS 6.1.4 雙系統免 DFU 跨分區解卡鎖**、**2026 App Store 修復**、**系統空間搶救**與**硬體故障診斷**。

---

## 開源專案與開發者致謝（Shout-outs）

這支 14 年前的裝置能在 2026 年重新運作，完全歸功於老 iOS 開源社群多年來累積的工具與研究。在進入正題前，先向所有原開發者致敬：

| 專案 / 開發者 | 授權 / 來源 | 在本次實作中的角色 |
| :--- | :--- | :--- |
| **[overcast302/hacktiv8](https://github.com/overcast302/hacktiv8)** | MIT | 負責第一關 **iOS 10.3.4 電信卡鎖繞過**，同時提供核心的 `lockdownd` 二進位補丁邏輯，是後續雙系統跨分區永久解除電信卡鎖的關鍵基礎 |
| **[staturnzz/procyon](https://github.com/staturnzz/procyon)** | MIT | 32-bit iOS 10.0–10.3.4 永久完美越獄（Untether）核心 |
| **[LukeZGD](https://github.com/LukeZGD)** | Open Source | 長期維護 32-bit 歷史越獄工具、Cydia Repo 與 Legacy iOS 生態系 |
| **[CoolBooter](https://coolbooter.com/)** | Freeware | 讓 32-bit 裝置能在單顆儲存空間內建立雙系統，重溫 iOS 6 的代表性工具 |
| **[kok3shiX (dora2ios)](https://dora2ios.web.app/)** | Freeware | 初期切入 iOS 10.3.4 越獄環境的引導工具 |
| **Pod** / **Computershik73** / **InvoxiPlayGames** | Cydia Repos | 維護 2026 年仍可修復舊版 iOS 驗證連線與 App Store 相容性的關鍵插件 |
| **Antigravity (AI 協作)** | — | 全程協助原始碼審查、二進位檔比對、跨分區流程設計與崩潰日誌判讀 |

> [!NOTE]
> **合法性與技術範圍聲明**
> - 本專案僅包含**純文字技術筆記與實測紀錄**，不提供、不分發任何 Apple 官方韌體（IPSW）或受版權保護之應用程式（IPA）。
> - 本文涉及之「解鎖」**僅限於老舊 32-bit 裝置的電信營運商 SIM 卡鎖（Carrier Lock）**；**完全不涉及、亦不提供**任何 Apple ID / iCloud 啟用鎖（Activation Lock）繞過方法。

---

## 目錄
1. [裝置條件與最終成果](#1-裝置條件與最終成果)
2. [階段一：iOS 10.3.4 繞過電信鎖與永久完美越獄（`hacktiv8` → `procyon`）](#2-階段一ios-1034-繞過電信鎖與永久完美越獄hacktiv8--procyon)
3. [階段二：CoolBooter iOS 6.1.4 雙系統與免 DFU 跨分區解卡鎖](#3-階段二coolbooter-ios-614-雙系統與免-dfu-跨分區解卡鎖)
4. [階段三：2026 年修復 iOS 10 App Store 與 Apple Music 廣播](#4-階段三2026-年修復-ios-10-app-store-與-apple-music-廣播)
5. [階段四：16GB 系統碟搶救與環境調校](#5-階段四16gb-系統碟搶救與環境調校)
6. [階段五：iOS 6.1.4 懷舊配置與 3D Cover Flow](#6-階段五ios-614-懷舊配置與-3d-cover-flow)
7. [附錄：硬體底層驗機與「隨機黑屏掉 DFU」故障排查](#7-附錄硬體底層驗機與隨機黑屏掉-dfu-故障排查)

---

## 1. 裝置條件與最終成果

| 項目 | 規格 / 狀態 |
| :--- | :--- |
| **測試裝置** | iPhone 5 (`iPhone5,2`, A1429 Sprint 16GB 白色，帶電信 SIM 卡鎖) |
| **主機環境** | 純 Windows PC（未裝 Linux / macOS 虛擬機） |
| **主系統成果** | **iOS 10.3.4 永久完美越獄**（重開機免重越、無須七天續憑證）、永久跳過電信卡鎖、App Store 可登入下載相容舊版 App、Apple Music 廣播正常運作 |
| **副系統成果** | **iOS 6.1.4（CoolBooter 1.5）**，無須卡貼、跨重開機永久跳過電信卡鎖，完整重現經典介面與 3D Cover Flow |

---

## 2. 階段一：iOS 10.3.4 繞過電信鎖與永久完美越獄（`hacktiv8` → `procyon`）

### 第一步：繞過電信 SIM 鎖進入系統（`hacktiv8`）
> **前情說明**：所謂「**電信卡鎖（Carrier Lock）**」是早期國外電信商合約機的限制——重刷系統後，開機啟用畫面必須插入原電信商（這台是美國 Sprint）的 SIM 卡才肯放行進主畫面，與鎖定 Apple ID 的「啟用鎖（Activation Lock）」不同。

這台卡鎖機重刷回官方 iOS 10.3.4 後，會直接卡死在「SIM 卡無效／無法啟用」畫面，連主畫面都進不去，更別說裝越獄或開 Cydia。因此**進入系統是最關鍵的第一步**：
- 在 Windows 上透過開源工具 **[`overcast302/hacktiv8`](https://github.com/overcast302/hacktiv8)** 執行 iOS 10.3.4 的電信卡鎖繞過（Hacktivation）。
- 完成後無需插入 Sprint 卡貼即可**直接進入 iOS 10.3.4 桌面**，當作純 Wi-Fi 機使用（只要不在手機上執行「清除所有內容和設定」，平時連接 iTunes 也不會被重新鎖回啟用畫面）。

### 第二步：從半完美越獄升級為永久完美越獄（`procyon`）
> **前情說明**：越獄分「半完美（重開機就失效，要重新點 App 啟用，且每七天需要接回電腦續憑證）」與「**完美越獄（Untether）**（像原廠系統一樣，關機再開還是越獄狀態）」。

順利進入桌面後，先透過半完美越獄（`kok3shiX`）取得越獄環境與 Cydia，再補裝開源的 **`procyon untether`**，就能把手機升級成重開機不失效的永久完美越獄。

#### 實作重點與避坑
- **認明正確來源**：在 Cydia 加入 `https://lukezgd.github.io/repo/`，安裝 `staturnz` 開發的 **`procyon untether`**。
- **避開同名陷阱**：Cydia 預設的 BigBoss 源裡有一個 2011 年的同名瀏覽器 App 也叫 `Procyon`，這是我在過程中誤裝的，提一下讓讀者注意。

### 上游程式碼審查小插曲
在確認越獄安全性、檢視 [`staturnzz/procyon`](https://github.com/staturnzz/procyon) 的原始碼（`untether/src/main.js`）時，在負責開機載入系統服務的 `load_daemons()` 函式中發現了兩處拼寫錯誤：
1. 第 189 行：`launchctl("unload", "/System/Lisbrary/NanoLaunchDaemons");`（`Library` 誤拼為 `Lisbrary`）
2. 第 200 行：`ls /etc/rc.d | while read item; do /etc/rc.d/$a; done;`（迴圈變數名稱為 `item`，執行卻引用了未定義的 `$a`）

由於第 183 行已先行手動啟動 `/usr/libexec/substrate`，絕大多數使用者不會察覺 `/etc/rc.d/` 的自啟腳本其實靜默失敗。發現後已順手提交一份 2 行的 Bugfix PR 回報給上游作者（[`staturnzz/procyon#2`](https://github.com/staturnzz/procyon/pull/2)）。

---

## 3. 階段二：CoolBooter iOS 6.1.4 雙系統與免 DFU 跨分區解卡鎖

這是整趟實作中技術含金量最高、也是原本網路資料最少的一關。

### 為什麼會卡關？
透過 **CoolBooter `1.5-release`** 切出空間安裝雙系統 iOS 6.1.4 後，因為這台 iPhone 5 原本帶有美國 Sprint 電信鎖，開進 iOS 6 會直接被鎖在「需要有效 SIM 卡」的啟用畫面。常見的三條路在這裡全部走不通：
1. **直接對 iOS 6 用 SSH 工具修補**：CoolBooter 剛裝好的 iOS 6 預設沒有 OpenSSH，卡在啟用畫面也進不去 Cydia 安裝。
2. **進 DFU 模式跑 SSH Ramdisk**（把迷你系統載入記憶體來改檔案）：除了需要 Linux/macOS 外，這台手機老化的儲存晶片（NAND）在 DFU 模式下經常直接卡死在 `Waiting for NAND`。
3. **直接刪除 `Setup.app`**：容易造成系統異常或卡恢復模式循環，不是乾淨的做法。

### 解法原理：從主系統（iOS 10）「跨分區」直接修補副系統（iOS 6）
> **原理解說**：雙系統其實只是把手機裡同一顆硬碟切出另一塊空間（`/dev/disk0s1s3`）來放 iOS 6。既然主系統 iOS 10 已經有最高權限，我們根本不必進 DFU，直接在 iOS 10 裡把「iOS 6 那塊硬碟」打開，幫裡面負責檢查 SIM 鎖的系統程式（`lockdownd`）改掉 **2 個位元組（2 bytes）**，讓它直接判定為已啟用，改完再安全關閉硬碟即可。

### 核心流程（Windows 透過 USB SSH 連入 iOS 10 主系統）

1. **確認副系統分區存在、掛載並備份原檔**：
   ```sh
   # 先確認 CoolBooter 的副系統分區（通常為 disk0s1s3 系統碟、disk0s1s4 資料碟）存在
   ls /dev/disk0s1s*

   mkdir -p /mnt3
   mount_hfs /dev/disk0s1s3 /mnt3
   cp -p /mnt3/usr/libexec/lockdownd /mnt3/usr/libexec/lockdownd.orig
   ```
2. **套用 `hacktiv8` 的 2-byte 補丁（無需重簽）**：
   將 `/mnt3/usr/libexec/lockdownd` 拉回電腦，套用 [`overcast302/hacktiv8`](https://github.com/overcast302/hacktiv8) 的 ARM Thumb 修補規則（強制 `should_hactivate = 1`；在本次實測的 `iPhone5,2` iOS 6.1.4 上，位址 `0x1aeae` 由 `02 46` 修改為 `01 22`）。
   *(註：CoolBooter 啟動 iOS 6 副系統時已對核心套用補丁停用簽章檢查〔AMFI〕，因此原地修改 2 bytes 無需另外重簽；**切勿**隨手執行不帶 XML 的 `ldid -S`，否則反而會洗掉 `lockdownd` 原本的系統權限宣告〔Entitlements〕。)*
3. **寫回、核對雜湊值並乾淨卸載**：
   ```sh
   chmod 0755 /mnt3/usr/libexec/lockdownd
   chown root:wheel /mnt3/usr/libexec/lockdownd
   sync
   umount /mnt3
   ```

> [!IMPORTANT]
> 寫回後務必核對 SHA-256 雜湊值確認傳輸無損，並**一定要執行 `sync` 與 `umount /mnt3`**。直接重開機未卸載可能會損毀 HFS+ 檔案系統。

**驗證結果**：從 CoolBooter 啟動 iOS 6.1.4 後直接進入桌面，不需卡貼、跨多次重開機依然有效。此跨分區流程也已於上游提交 Feature Proposal Issue（[`overcast302/hacktiv8#56`](https://github.com/overcast302/hacktiv8/issues/56)）與作者討論整合可能性。

---

## 4. 階段三：2026 年修復 iOS 10 App Store 與 Apple Music 廣播

### 為什麼老系統無法登入 App Store？
並非 Apple 完全關掉了伺服器，而是 2016 年的 iOS 10 登入驗證流程與傳輸協定已經跟不上現代 Apple ID 的安全要求，導致就算收得到雙重驗證碼，最後仍會跳出「無法連接 iTunes Store」。

### 實測有效的三個關鍵插件
在安裝並登入帳號前，我們先於電腦端解開 `.deb` 安裝包，檢查了 32-bit 執行架構（`armv7`/`armv7s`）與內部連線字串，確認僅對 Apple 官方驗證網域作用後才安裝：

| 插件名稱 | 來源 Repo | 作用說明 |
| :--- | :--- | :--- |
| **`GSAConnectionPatch`** | `http://repo.podpod123.com/` | 修正舊系統 Apple ID 驗證（GSA）的連線異常 |
| **`StoreAuthFix`** | `https://computershik73.github.io/repo/` | 修復 App Store / iTunes Store 的登入驗證請求 |
| **`Checkmate, Store!`** | `http://cydia.invoxiplaygames.uk/` | 解除舊硬體在 App Store 下載「最後相容舊版本」的限制 |

安裝完成後重啟商店相關背景服務讓補丁生效：
```sh
killall -9 akd itunesstored appstored storeaccountd
```

### 實測成果與安全習慣
- **可用項目**：App Store 可正常登入並下載歷史已購舊版 App；**Apple Music 廣播**可正常串流播放。
- **資安防護**：完成所有底層調整後，**移除已不需要的 `OpenSSH`** 以關閉遠端入口，並保持該裝置上的 **iCloud 同步關閉**，避免與主力裝置資料混用。

---

## 5. 階段四：16GB 系統碟搶救與環境調校

> **前情說明**：iOS 把 16GB 儲存空間分成兩塊——「**系統碟（`/`）**」只放作業系統與越獄插件（容量非常小）；「**資料碟（`/var`）**」放照片、App 與 CoolBooter 雙系統。所以就算剩餘空間看起來還有好幾 GB，系統碟還是可能先爆滿。

裝完必要套件後，這台 iPhone 5 的系統碟僅剩 **17 MB**。

### 實測失敗的作法（避雷紀錄）
- **將 `/Applications/*.app` 移到資料碟再建立軟連結（symlink）**：在 iOS 10 上實測會導致系統桌面索引（`lsd` / `uicache`）跳過軟連結的 App，圖示直接從桌面消失。實測後已全數還原回 `/Applications/`。

### 安全釋出 186 MB 的作法
檢查目錄容量後，發現 `/System/Library/LinguisticData/` 內建了超過 70 個用不到的外語詞庫。決定僅保留中文（`zh*`）、英文（`en*`）、日文（`ja*`）、韓文（`ko*`）及基礎索引檔（`Info.plist`、`Latn`、`Cyrl`），移除其餘 71 個冷門語系包後，系統碟可用空間安全提升至 **203 MB**，系統穩定無異狀。

### 其他順手修掉的小毛病
- **相機九宮格開關無效**：檢查發現偏好設定檔 `/var/mobile/Library/Preferences/com.apple.camera.plist` 損毀成亂碼，備份後重建乾淨的二進位 plist（`bplist00`）並寫入 `CAMUserPreferenceShowGridOverlay = True` 即恢復。
- **插件衝突排查**：曾誤裝偏新版本架構的 `Moveable9 (1.0.0~beta29-32)`，啟用即觸發安全模式（Safe Mode）；解包後確認其修改的狀態列元件與 `Zeppelin`、`BatteryLife` 衝突。老系統安裝美化插件前務必先核對版本與架構。
- **清理失效 Cydia 來源**：移除已永久下線的舊源（如 `repo666.ultrasn0w.com`、`dora2ios.github.io/repo`），消除每次刷新的錯誤警告。

---

## 6. 階段五：iOS 6.1.4 懷舊配置與 3D Cover Flow

進到 iOS 6.1.4 後，定位成輕量懷舊音樂與收藏機：
- **基礎修正**：安裝 `tlsroot.litten.ca` 根憑證修正過期 HTTPS 連線，並安裝 `SIM Alert Suppression` 關閉未插卡提示。
- **經典介面強化**：`NCSettings`（下拉通知中心快捷開關）、`NCMusicGestures`（通知中心音樂資訊與手勢控制）、`BatteryLife`、`iFile`、`IPA Installer`、`AppSync Unified` 與復古社群套件 `RetroGram`。
- **重現 3D Cover Flow**：
  1. 在 Windows 安裝 Microsoft Store 版 iTunes，**插上手機前務必先到「偏好設定 → 裝置」勾選「避免 iPod、iPhone 和 iPad 自動同步」**（防止誤動資料或影響主力機）。
  2. 先把 MP3 的歌手、專輯名稱與封面圖（ID3 標籤）補齊再拖進手機（這部分我也另外寫了一支小工具自動整理曲目資訊與專輯封面，不過考量到版權問題並未放上 GitHub）。
  3. 打開 iOS 6 內建「音樂」App 並把手機橫放，經典的 **3D Cover Flow** 唱片牆就回來了。

---

## 7. 附錄：硬體底層驗機與「隨機黑屏掉 DFU」故障排查

在測試期間，手機曾在待機電量仍有 60% 的情況下突然黑屏，接上電腦發現直接掉入 DFU 模式（`PID_1227`）。為避免盲目重刷或誤刪無辜插件，採用以下兩步做硬體與系統取證：

1. **IOKit 底層硬體資訊核對（`ioreg -lw0` / `IODeviceTree`）**：
   - 確認為 2013 年富士康鄭州出廠原裝主機板、原廠 Sony 前後鏡頭與 SanDisk 16GB NAND；僅電池更換過副廠（循環 124 次、健康度約 84%）。
2. **讀取系統核心崩潰日誌（`/var/mobile/Library/Logs/CrashReporter/panic-*.ips`）**：
   - 直接在日誌中定位到致命錯誤：
     ```text
     WMR_PANIC: "Sequencer Timeout!" drivers/apple/h2fmi/fmiss_ppn.c:431
     ```
     並伴隨另一筆 `CRC ERR!` 校驗錯誤。

> **診斷結論**：`h2fmi` / `WMR_PANIC` 屬於蘋果底層快閃記憶體（NAND）控制器的硬體層級報錯。這證明隨機黑屏並非越獄插件或電池造成，而是 **14 年高齡 NAND 顆粒本身的偶發讀寫超時**——同時也印證了為什麼在階段二進 DFU 時會卡在 `Waiting for NAND`。確認是硬體自然老化後，將這台裝置定位為純懷舊玩具機、不存放重要資料，即可安心把玩。

---

> 如果這份筆記對同樣在 2026 年研究老 iPhone 的你有幫助，歡迎按個 Star ⭐ 或開 Issue 一起交流！
