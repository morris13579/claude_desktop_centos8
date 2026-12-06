# Claude Desktop CentOS 8 離線安裝與打包

## 6.28899.6 測試版與安裝

在 CentOS 8 相容的 EDA 測試機，6.28899.6 修正版已開啟主畫面及 Gateway 設定畫面；測試使用佔位 Gateway，**尚未驗證此版本對實際內網模型發送對話**。下方第 2 至 4 節的 GitHub 加密分割檔仍是 **5.11492.5**，不要將它們誤認為新版。6.28899.6 安裝包尚未上傳，以下適用於已取得新版安裝包的人。

新版離線包包含應用 Flatpak、Freedesktop 26.08 runtime、Claude Code 2.1.330 對話元件及安裝腳本，不包含真實 Gateway 網址或金鑰。目標機先備妥 `flatpak`、`zstd`、`tar` 和 `sha256sum`，在有圖形桌面的 x86_64 一般使用者帳號執行：

```bash
mkdir -p claude-desktop-6.28899.6
tar -xf claude-desktop-6.28899.6-offline.tar -C claude-desktop-6.28899.6
cd claude-desktop-6.28899.6
bash install-and-open.sh
```

安裝腳本會驗證對話元件的 SHA-256、安裝兩個 Flatpak、安放對話元件並以 Gateway 模式開啟程式。首次開啟的 `127.0.0.1:18777` 與測試金鑰是佔位值，請在 **Open Setup → Connection → Gateway** 換成實際服務、認證方式、金鑰與模型，再測試連線。目標機須能連到該內網服務。

這個腳本用於**全新安裝**：偵測到既有第三方設定時會停止，避免覆寫；已有設定的使用者應先備份，再規劃升級，勿直接刪除原有設定。重新啟動時可用：

```bash
flatpak run --env=ZYPAK_ZYGOTE_STRATEGY_SPAWN=0 com.anthropic.ClaudeDesktop --disable-gpu
```

新版測試將 zypak 的 zygote 訊息緩衝上限由 12,288 擴大至 131,072 bytes，以處理新版 Electron 啟動訊息。`build/zypak-sandbox` 是測試用 x86_64 修正版，基於 [zypak](https://github.com/refi64/zypak) commit `693a71c5ffa80ec9c9ce2ae03b1ccc493c698e53`；SHA-256 為 `10ca82214f45d64ce2b32d6e7dbc1aeb1829296f24071a4588c46fad94dcb570`，授權見 `build/zypak-LICENSE`。Docker 建置流程已加入該元件與啟動環境設定，**修改後的完整 Docker 重建尚未驗證**，未來下載新版後仍須在目標環境測試。

這個專案記錄如何把 Claude Desktop 封裝為 x86_64 Flatpak，供無法直接連外的 CentOS 8 相容桌面環境使用。應用程式使用 Flatpak 內的 Freedesktop 26.08 執行環境，避免直接依賴 CentOS 8 的舊版 glibc。這是**非官方 Flatpak 封裝**，不包含系統 Flatpak RPM、模型服務或正式 API 金鑰。

目前封裝使用 Claude Desktop Debian 版 **5.11492.5**、Freedesktop Platform **26.08**、Electron2 BaseApp **26.08**。一台測試機與一台離線 CentOS 8 相容機器已開啟介面；後者補上 Desktop 指定的 Claude Code **2.1.325** 元件後，已透過內網 Gateway 完成一筆 Desktop 對話。不同系統、桌面、Gateway 和模型仍須各自驗證。

> 套件以 GPG 對稱加密並分割在此儲存庫。密碼需另外取得，請勿放入儲存庫。此儲存庫公開，加密密碼若太簡單不適合保護敏感資料。因為 GitHub 對單檔大小有限制，請下載所有分割檔；不需要 `git clone`。

## 1. 先決條件

- 目標機為 `x86_64`、有可用圖形桌面及一般使用者帳號。
- 系統已安裝可用的 `flatpak`、`gpg`、`sha256sum`、`tar` 和 `zstd`。可用 `uname -m`、`flatpak --version`、`gpg --version`、`zstd --version` 檢查。
- 如果缺少 Flatpak 或其他工具，須另在可上網機器準備適合目標發行版的 RPM 和依賴，透過組織允許的離線方式安裝；本專案未提供這些 RPM。
- Gateway 必須可由 Flatpak 存取，且支援 Desktop 所需的 Anthropic Messages API。真正的 API 金鑰、服務路由和模型由使用者自行提供。
- 官方上游程式及重新散布應遵守適用的授權條款。

## 2. 下載並傳入檔案

在可上網的中間電腦，下載並依組織允許的方式傳入 Linux：

- Desktop 封裝：`claude-desktop.tar.gpg.part00` 至 `claude-desktop.tar.gpg.part07`，共 8 個分割檔。
- 對話元件：`claude-code-2.1.325.zst.gpg.part00` 至 `claude-code-2.1.325.zst.gpg.part02`，共 3 個分割檔。
- 修正版啟動設定腳本：[open3p.sh](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/open3p.sh)，下載時另存為 `open3p-fixed.sh`，與分割檔放在同一目錄。

直接下載網址的格式如下，分別替換最後兩位數字：

- `https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop.tar.gpg.part00`
- `https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-code-2.1.325.zst.gpg.part00`

在目標機切換到存放分割檔的目錄。所有命令均以一般使用者執行，除安裝系統套件另有需要外不需要 sudo。

## 3. 還原並安裝 Desktop

```bash
cat claude-desktop.tar.gpg.part* > claude-desktop.tar.gpg
sha256sum claude-desktop.tar.gpg
```

合併後 SHA-256 必須為：

```text
920de4b339482749e7fe9f5958d55e425f4991fc75d68479f41aae3c5db3ca9e
```

確認後解密、解壓縮，再執行安裝腳本：

```bash
gpg --output claude-desktop.tar --decrypt claude-desktop.tar.gpg
tar -xf claude-desktop.tar
cp open3p-fixed.sh open3p.sh
bash install-and-open.sh
```

GPG 會互動要求密碼。腳本使用 `flatpak install --user --noninteractive --no-deps` 安裝本封裝附帶的 runtime 和應用，並呼叫 `open3p.sh` 建立第三方模式設定。若使用者已有 `Claude-3p/configLibrary` 或 `claude_desktop_config.json`，腳本會停止以免覆寫，請先檢查和備份現有設定。

**必須先替換腳本：**目前加密封裝內附的是舊版 `open3p.sh`，其建立的 `_meta.json` 缺少 `entries`，會造成 Gateway 設定視窗顯示 `Couldn't load configuration`。GitHub 上的獨立 `open3p.sh` 已補上正確清單；上面的 `cp` 用修正版覆蓋解壓出來的舊版，不會修改既有使用者設定。此更新不會自動修改已下載的加密封裝。

初始設定的 `http://127.0.0.1:18777`、`local-test-only` 和模型名稱只是**佔位測試值**。看到無法連線是預期的，並不代表模型已設定。一般模式會嘗試載入外部服務，在完全離線環境可能出現白畫面；測試使用的是第三方模式。

日後重新啟動：

```bash
flatpak run --env=ZYPAK_ZYGOTE_STRATEGY_SPAWN=0 com.anthropic.ClaudeDesktop --disable-gpu
```

若看到登入鑰匙圈解鎖提示，需使用該使用者既有的鑰匙圈密碼；取消後介面仍可能開啟，但安全儲存憑證等功能可能不可用。不要刪除既有鑰匙圈來略過此提示。

## 4. 離線補齊 Desktop 對話元件

上述 Desktop 版本在建立本機對話工作階段時會尋找 Claude Code 2.1.325。目標機無法對外時，日誌可能反覆嘗試從 `downloads.claude.ai` 下載 `linux-x64/claude.zst`，介面停在 **Preparing session**。以下做法是針對本封裝和此版本，並已在測試機完成對話；更新 Desktop 版本後，所需版本、校驗值與目錄可能改變。

先在分割檔所在目錄合併與校驗：

```bash
cat claude-code-2.1.325.zst.gpg.part* > claude-code-2.1.325.zst.gpg
sha256sum claude-code-2.1.325.zst.gpg
```

加密檔 SHA-256：

```text
79b4922d1da64233cf38d309442e87da9de8a38d00de4d92f0bb51b4d1bccb85
```

```bash
gpg --output claude-2.1.325.zst --decrypt claude-code-2.1.325.zst.gpg
zstd -d claude-2.1.325.zst -o claude-2.1.325
sha256sum claude-2.1.325.zst claude-2.1.325
```

確認壓縮檔與解壓檔的 SHA-256 分別為：

```text
00b1b977bcc3f32eb69129f0ac3277aafb1aecbfb87c17c0af53806832ed436a  claude-2.1.325.zst
0dc4f4a9a165fc60746d7ae8489712e5fc352f1e7ad4eb22e7141bd0812eb0cf  claude-2.1.325
```

第二個值也可對照 [Anthropic 2.1.325 官方 manifest](https://downloads.claude.ai/claude-code-releases/2.1.325/manifest.json)。檔案來源為官方 `https://downloads.claude.ai/claude-code-releases/2.1.325/linux-x64/claude.zst`。

先退出 Desktop，確認以下目標檔案不存在，避免覆寫其他安裝；此目錄與標記格式是此 Desktop 版本實際觀察到的實作細節：

```bash
flatpak kill com.anthropic.ClaudeDesktop
engine_dir="$HOME/.var/app/com.anthropic.ClaudeDesktop/config/Claude-3p/claude-code/2.1.325/00b1b977bcc3"
mkdir -p "$engine_dir"
if [ -e "$engine_dir/claude" ] || [ -e "$engine_dir/.verified" ]; then
  echo '已有元件，請先檢查，不覆寫'
else
  install -m 755 claude-2.1.325 "$engine_dir/claude" &&
    printf '%s' '00b1b977bcc3f32eb69129f0ac3277aafb1aecbfb87c17c0af53806832ed436a' > "$engine_dir/.verified" &&
    chmod 600 "$engine_dir/.verified"
fi
```

再使用第 3 節指令重新開啟 Desktop，建立新的對話。`.verified` 放的是官方壓縮檔的 SHA-256；安裝之前也必須確認解壓後執行檔的 SHA-256，以免錯誤標記檔案。這個方式不會修改既有的系統 Claude Code 安裝。

## 5. 連接內網 Gateway

第 3 節的修正版腳本建立的 Gateway 資料只是佔位值。先開啟 Desktop 的第三方推論設定視窗，在 **Connection → Gateway** 填入實際的 Gateway base URL、API 金鑰及 Gateway auth scheme，並依服務設定可用的模型名稱；按 **Apply Changes** 儲存，必要時重新啟動 Desktop。可使用介面中的 **Test connection** 輔助檢查，再建立對話確認實際能收到回覆。不同 Gateway 所需的網址、認證方式及模型名稱不一定相同。

如果介面提示金鑰未加密儲存在電腦上，代表它未受 Desktop 的安全儲存機制保護；請依本機安全需求處理。不要公開設定檔、金鑰或包含憑證的日誌。

第三方模式的使用者設定位於：

```text
~/.var/app/com.anthropic.ClaudeDesktop/config/Claude-3p/configLibrary/
```

`_meta.json` 的 `appliedId` 指向同目錄中對應的設定檔；修改前請關閉 Desktop 並備份。設定檔中可包含敏感 API 金鑰，應限制權限為 `600`、目錄為 `700`，不要將實際金鑰加入 Git、命令列歷史或分享的日誌。配置欄位與範例以 [Claude Desktop 官方第三方配置說明](https://claude.com/docs/third-party/claude-desktop/configuration-format) 為準。

此次測試中，Claude Code 的 `ANTHROPIC_BASE_URL` 和 Desktop Gateway 指向同一個本機位址 `http://127.0.0.1:16079`，使用者環境由本機 tunnel 連接內網服務；這不是其他環境的通用值。未帶認證的 `curl` 收到 401 僅表示服務要求認證，不能證明金鑰錯誤。

Desktop 對模型路由名稱有驗證，不符合其規則的名稱可能會被移除。測試環境的 Gateway 提供 `claude-local-llm`，Desktop 已接受此路由且實際對話有回覆。**不同路由名稱不一定指向同一個底層模型**，請由 Gateway 管理者確認對應關係。手動設定模型清單及停用模型自動探索的概念範例：

```json
{
  "inferenceProvider": "gateway",
  "inferenceGatewayBaseUrl": "http://127.0.0.1:16079",
  "inferenceGatewayApiKey": "請在本機安全填入，不要提交",
  "inferenceGatewayAuthScheme": "x-api-key",
  "inferenceModels": [{"name": "claude-local-llm"}],
  "modelDiscoveryEnabled": false,
  "chatTabEnabled": true
}
```

模型 ID 和認證方式必須依實際 Gateway 修改；如果手動修改既有檔案，應先關閉 Desktop 並備份，保留其他必要欄位，修改後重啟 Desktop。離線日誌中也可能出現向 Anthropic 外部服務請求逾時，這些紀錄本身不能證明內網推論已失敗。

若舊版安裝後的設定頁出現 `Couldn't load configuration`，請檢查 `_meta.json`：舊版腳本只寫入 `appliedId`，缺少 `entries`。本次在離線機器備份索引後，補上指向既有設定 ID 的 `entries`，按 Retry 已可載入設定介面。修正版 `open3p.sh` 僅用於全新初始化；它會拒絕覆寫現有設定，不要直接執行它來修復已設定的電腦。

## 6. 匯入既有 Claude Code 對話

Claude Code 的終端機對話通常存放在 `~/.claude/projects/`；Desktop 的側欄則使用自己的本機索引。選取工作資料夾可讓 Desktop 使用該資料夾，但不保證舊對話會自動出現在側欄。這個版本的 Desktop 提供 **Help → Troubleshooting → Import Claude Code CLI Sessions** 匯入功能。

### 開放家目錄與舊對話目錄

本次測試使用同一個 Linux 帳號，並讓 Desktop 可讀寫該帳號的家目錄及 Claude Code 對話目錄。先退出 Desktop，再以該使用者執行：

```bash
flatpak override --user --filesystem=home --filesystem="$HOME/.claude/projects:rw" com.anthropic.ClaudeDesktop
flatpak override --user --show com.anthropic.ClaudeDesktop
```

這會授予 Desktop 廣泛的檔案讀寫權限，包括可能含有敏感資料的家目錄檔案；Linux 原有的檔案權限及 Flatpak 特殊路徑限制仍然適用。明確指定 `.claude/projects:rw`，也可覆蓋先前針對該目錄設定的唯讀或拒絕規則。此設定不會自動開放其他使用者的家目錄。

重新開啟 Desktop 後，可先檢查沙箱能否列出原始對話目錄：

```bash
flatpak run --command=ls com.anthropic.ClaudeDesktop "$HOME/.claude/projects"
```

能列出檔案不代表對話已匯入，也不保證每個舊工作階段都能接續。若不需要家目錄的廣泛存取，請自行評估只開放所需目錄；本次成功結果是以上述設定驗證，未驗證最小權限組合。

### 備份索引並使用內建匯入器

匯入或其他索引變更前，先退出 Desktop 並備份目前的 Desktop 索引；若目錄不存在，請先檢查目前使用的 profile，而不是建立空索引覆寫資料：

```bash
index_dir="$HOME/.var/app/com.anthropic.ClaudeDesktop/config/Claude-3p/claude-code-sessions"
if [ -d "$index_dir" ]; then
  cp -a "$index_dir" "${index_dir}.backup-$(date +%Y%m%d-%H%M%S)"
else
  echo "找不到 Desktop 對話索引，請確認 profile"
fi
```

重新開啟 Desktop 後，選擇你確實信任、曾用 Claude Code 工作的資料夾，再從 **Help → Troubleshooting → Import Claude Code CLI Sessions** 掃描。依匯入器提示操作，並開啟幾筆紀錄核對內容；若需要繼續對話，也要測試能否送出新訊息和保留新紀錄。

Desktop 的 **Trust this workspace** 提示表示程式可能讀取、寫入或執行該資料夾的檔案，不只是讀取對話；只信任你認可的工作目錄，不要為了匯入而直接信任整個家目錄或其他使用者的專案。

本次在離線機器驗證：開放上述權限並重新啟動後，匯入器找到並匯入 **23 個工作階段**；已實際開啟其中一個，確認舊對話內容與執行紀錄可顯示。比對當時 `~/.claude/projects` 下各專案目錄的主要 JSONL 檔案，40 個檔案中有 23 個對應到 Desktop 索引，另外 17 個未對應。尚未確認這 17 個是否都是可匯入的完整對話，也沒有確定它們被略過的原因；不應將讀取成功或匯入數量視為全部對話均已匯入。不同環境和版本的結果可能不同。

若要撤銷本節設定的家目錄與對話目錄存取，先退出 Desktop，再執行：

```bash
flatpak override --user --nofilesystem=home --nofilesystem="$HOME/.claude/projects" com.anthropic.ClaudeDesktop
```

這會加入拒絕存取規則，不會刪除原始對話；也可能影響其他工作目錄、已匯入對話的讀取或接續。若原先自行設定過其他目錄權限，請用 `flatpak override --user --show com.anthropic.ClaudeDesktop` 檢查，並依需求調整。

## 7. 在可上網機器重新製作 Flatpak

現有封裝是將 **官方預先編譯的 Debian 應用樹重新封裝**，不是從 Claude Desktop 原始碼編譯。Electron2 BaseApp 已提供 zypak；應用使用 zypak wrapper 搭配 Flatpak sandbox。不要把 Desktop 預設以 root 執行，也不要為了排障隨意關閉 sandbox。

### Docker 一次性建置（建置已測試，目標端待驗證）

在可上網的 x86_64 Docker 主機建置及執行下列容器，它會從 Anthropic APT 來源自動下載當時的最新版 Desktop，取得 Desktop 內記載的 Linux Claude Code 元件並核對雜湊，使用 Flatpak 26.08 執行環境重新封裝。產物寫入 `output` 的版本與時間子目錄，容器結束後不需要持續運行。目標機不需要 Docker，但需要 Flatpak 和 zstd。

已在 Docker 測試主機完成一次建置：自動下載 Desktop 5.11492.5、取得相符的 Claude Code 2.1.325 並通過雜湊校驗，產出 tar 後容器以 exit code 0 結束。**這次 Docker 產物尚未在 CentOS 目標機實際安裝或開啟。**上游版本、應用結構、內嵌清單或 runtime 需求可能變更；建置成功不保證新版能在 CentOS 8 啟動。請先在測試機驗證，保留原版與使用者資料。新版如果改變套件格式或目錄，流程會停止並需要調整。

取得完整專案檔案後，在儲存庫根目錄執行（Linux）：

```bash
mkdir -p output
docker build --platform linux/amd64 -f build/Dockerfile -t claude-desktop-builder .
docker run --rm --platform linux/amd64 \
  --mount "type=bind,src=$(pwd)/output,dst=/output" \
  claude-desktop-builder
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force output | Out-Null
docker build --platform linux/amd64 -f build/Dockerfile -t claude-desktop-builder .
docker run --rm --platform linux/amd64 `
  --mount "type=bind,src=$((Resolve-Path output).Path),dst=/output" `
  claude-desktop-builder
```

若要指定仍存在於官方 APT 套件庫的版本，例如 `6.28899.6`，在 `docker run` 中加入環境變數 `-e CLAUDE_DESKTOP_VERSION=6.28899.6`。不設定時仍下載最新版；若指定版本已被官方移除，建置會失敗。修改建置腳本後需重新執行 `docker build`，既有映像檔不會自動更新。

產物包含 `claude-desktop-offline.tar`、`SHA256SUMS` 和 `BUILD-INFO.txt`。tar 包含 Desktop、runtime、對應 Claude Code 元件、修正版啟動設定及全新安裝腳本；不包含系統 Flatpak RPM。檢查雜湊後將 tar 傳到目標機、解壓並執行 `bash install-and-open.sh`。產物未加密，如需放在公開位置必須另行加密。此安裝腳本會拒絕覆寫既有第三方設定，尚不是現有安裝的升級程序。

如果使用 Portainer，建置容器時可將一個專用 volume 掛到 `/output`，並將 restart policy 設為 `None`；容器結束後產物仍保留在 volume。可從 Docker 主機用 `docker cp <已停止的容器名稱>:/output/<產物目錄> ./` 複製出來。重新啟動該容器會再次查詢並封裝當時可取得的最新版；請確認新的執行以 exit code 0 結束。容器內執行的 `flatpak build-export --disable-sandbox` 只關閉容器內圖示驗證程序的巢狀沙箱，並不改變產物執行時的 Flatpak 沙箱。

### 原始手動建置方式

準備：

1. 可上網、`x86_64` 的 Linux 建置環境，安裝 `flatpak`、`ostree`、`ar`、`tar`、`sed` 及標準 coreutils。
2. 在該環境安裝 Freedesktop Platform 和 SDK 26.08、Electron2 BaseApp 26.08，確保 OSTree repo 內有相應 refs；套件可能隨上游更新，固定版本與 commit 才能重現舊結果。
3. 取得官方 Debian `claude-desktop_5.11492.5_amd64.deb`，SHA-256 為 `b96208b207e450b740f7dbe304f6077fed80e7f3d37ddd545991c4e8201564cf`。官方 apt 下載來源：`https://downloads.claude.ai/claude-desktop/apt/stable/pool/main/c/claude-desktop/`。
4. 將本儲存庫的 `build/rebuild.sh`、`build/reference.tar` 和 Debian 檔放進**新的空建置目錄**。`reference.tar` 是 wrapper、desktop 檔、metainfo 和圖示，不包含 Debian 應用或執行環境。

建置腳本按實際封裝流程重建：從 OSTree checkout Electron2 BaseApp，解開 Debian 的 `data.tar.xz`，將應用樹和 wrapper 放入 `/app`，用 `flatpak build-finish`、`build-export`、`build-bundle` 產生應用及 runtime bundle。例如 user installation 的 OSTree repo 路徑：

```bash
export OSTREE_REPO="$HOME/.local/share/flatpak/repo"
# 如果 repo 中 BaseApp 使用 app ref，可自行改為 app/org.electronjs.Electron2.BaseApp/x86_64/26.08
export BASE_REF="runtime/org.electronjs.Electron2.BaseApp/x86_64/26.08"
bash rebuild.sh
```

原測試採用的上游 commit：Platform `df26daaf9d07610b4a72cc4585566194051275ac68396597b06474396f66427c`、SDK `a1b744b072d9f55d061e35382547ae80dad8d92abecc1da7dc1818de2daabfd3`、BaseApp `b91eabd5bd9a7ac4f7684aeba9126ec381d8c87be64cb834b775ffc35915a541`。上游可能不再保留這些 commit；請自行確認取得方式與可信來源。原測試以 OSTree static delta 將材料搬到離線建置機，BaseApp 另建立了 `app/...` ref 供 checkout。

**重建限制：** `build/rebuild.sh` 是根據當時手動步驟整理的配方，尚未在乾淨建置環境重新跑過；上游 ref、runtime 或打包工具不同都可能需要調整，產物也不保證位元組完全相同。原測試 bundle SHA-256：

```text
332ab9da1928fc14861bf0355d12f5c27de5d657c7fbca9f7ee339295441f31a  claude-desktop-offline.flatpak
6accbf58ac369f769003c62120a5c907b72881cbdb5dc9b86014cb77233ca84c  freedesktop-platform-26.08.flatpak
```

完整離線部署還需要將新 bundle、第三方模式的安全設定方式，以及 Desktop 指定版本的對話元件一起準備；請先在與目標相近的測試機驗證，不要把本機 API 金鑰打進封裝。
