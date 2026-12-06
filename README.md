# Claude Desktop CentOS 8 離線安裝

本專案提供非官方 x86_64 Flatpak 封裝，使用 Freedesktop Platform 26.08，適合無法對外連線的 CentOS 8 相容圖形桌面。此版本為 Claude Desktop **6.28899.6**，包含 Claude Code **2.1.330**。在 EDA 測試機已確認主畫面及 Gateway 設定畫面可以開啟，實際內網模型連線尚需在目標機驗證。

套件未加密。外層檔案清單與安裝腳本已檢查；測試機 Flatpak 的內層個人資料檢查未完成，請評估後再分享。

## 下載並傳入

從本儲存庫下載下列 8 個檔案，放在同一個目錄，傳入目標機；不需要 git clone：

- [part00](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part00)
- [part01](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part01)
- [part02](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part02)
- [part03](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part03)
- [part04](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part04)
- [part05](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part05)
- [part06](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part06)
- [part07](https://raw.githubusercontent.com/morris13579/claude_desktop_centos8/main/claude-desktop-6.28899.6.tar.part07)

目標機需要 `flatpak`、`zstd`、`tar`、`sha256sum`、x86_64 CPU 和可用桌面。若缺少系統工具，需另外準備相容的離線 RPM 與依賴。

## 安裝與啟動

以一般使用者在分割檔所在目錄執行：

```bash
cat claude-desktop-6.28899.6.tar.part0* > claude-desktop-6.28899.6-offline.tar
printf '%s  %s\n' '0af9aa67cea5eb4b27414feb4efe7e126651445f36d0a6dd62581117ee823e0f' 'claude-desktop-6.28899.6-offline.tar' | sha256sum -c -
mkdir -p claude-desktop-6.28899.6
tar -xf claude-desktop-6.28899.6-offline.tar -C claude-desktop-6.28899.6
cd claude-desktop-6.28899.6
bash install-and-open.sh
```

腳本安裝應用及 runtime、檢查並安裝 Desktop 對話元件，再建立 Gateway 測試設定。它適用於全新安裝：若偵測到既有第三方設定會停止，請先備份並確認升級方式，勿刪除既有設定。初始 `127.0.0.1:18777` 和 `local-test-only` 是佔位值；在 **Open Setup → Connection → Gateway** 輸入實際內網 Gateway 網址、認證方式、金鑰及模型，儲存並測試連線。

日後重新開啟：

```bash
flatpak run --env=ZYPAK_ZYGOTE_STRATEGY_SPAWN=0 com.anthropic.ClaudeDesktop --disable-gpu
```

離線包包括 `claude-desktop-offline.flatpak`、`freedesktop-platform-26.08.flatpak`、`claude-engine.zst`、版本及校驗資訊和安裝腳本，不提供系統 Flatpak RPM 或實際模型服務。新版套件含修正版 zypak，解決測試時新版 Electron 的啟動訊息截斷問題。

## Docker 重新建置

在可連網的 Docker 主機，從此儲存庫根目錄執行：

```bash
docker build -f build/Dockerfile -t claude-desktop-builder .
mkdir -p output
docker run --rm --privileged -v "$(pwd)/output:/output" claude-desktop-builder
```

未指定版本時會從上游 APT 下載當時最新的 Desktop；指定版本可加 `-e CLAUDE_DESKTOP_VERSION=6.28899.6`。建置會下載 runtime 與 Desktop 要求的 Claude Code 元件，輸出 tar、校驗值與版本資訊。上游版本及環境可能改變，修改後的完整 Docker 重建流程尚未重新驗證，產物須先在目標系統測試。

修正版 `build/zypak-sandbox` 基於 [zypak](https://github.com/refi64/zypak) commit `693a71c5ffa80ec9c9ce2ae03b1ccc493c698e53`，授權見 `build/zypak-LICENSE`。SHA-256：`10ca82214f45d64ce2b32d6e7dbc1aeb1829296f24071a4588c46fad94dcb570`。