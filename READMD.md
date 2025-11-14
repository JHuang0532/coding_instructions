# 專案開發規範自動下載 (Project Guidelines Setup)

為了確保所有專案遵循一致的 GitHub Copilot 與開發指引，請執行以下指令將規範文件同步至本專案。

此指令會從中央倉庫抓取所有 `.md` 規範檔案，但**會自動排除** `README.md` 以及根目錄資料夾，直接將檔案下載至當前目錄。

## 🚀 快速安裝 / 更新指令

請直接複製以下整段程式碼，貼上至您的終端機 (Terminal) 並按下 Enter 執行：

```bash
curl -s https://api.github.com/repos/JHuang0532/coding_instructions/contents | \
grep -oE '"name": "[^"]+\.md"' | \
cut -d '"' -f 4 | \
grep -v "^README.md$" | \
while read -r file; do \
    echo "⬇️  正在下載: $file"
    curl -s -O "https://raw.githubusercontent.com/JHuang0532/coding_instructions/main/$file"
done && echo "✅ 所有規範文件已更新完成！"
```