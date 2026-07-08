# Studio OS — 影像接案整合工作站

macOS(Apple 晶片)桌面軟體的官方發行處。

- 到右側 **Releases** 下載最新版 DMG 安裝。
- 精簡版免費試用;完整版需啟用碼解鎖全部模組。
- 本 repo 僅存放發行檔,不含原始碼。

## 安裝步驟

1. 到 [Releases](../../releases/latest) 下載最新的 `.dmg`。
2. 打開 DMG，把「Studio OS」拖進「應用程式」。
3. 打開 App。

## 如果看到「Studio OS 已損毀,無法打開」

這不是檔案真的壞掉,是 macOS 對「從網路下載的檔案」的例行檢查(Gatekeeper)。因為這套軟體目前沒有付費的 Apple 開發者憑證,瀏覽器下載下來的檔案會被系統擋下來。

打開「終端機」(Terminal),貼上以下指令(依照你把 App 放的位置調整路徑),按 Enter:

```bash
xattr -cr "/Applications/Studio OS.app"
```

如果你是放在桌面而不是「應用程式」,改成:

```bash
xattr -cr "$HOME/Desktop/Studio OS.app"
```

跑完後重新打開 App 就可以正常使用了。之後的版本更新可以在 App 內用「立即更新」一鍵完成,不會再遇到這個問題。
