2026 11 13 created

markdown筆記技巧 VSCODE

1.所有的檔名結尾都要是.md

2.設定類
- VS Code 支援在重新命名或移動 Markdown 檔案時，自動更新其他 Markdown 文件中的連結
在 settings.json 加上：
```json
{
  "markdown.updateLinksOnFileMove.enabled": "always"
}
```

- 把指定內容加入快捷鍵。設定好之後，在 Markdown 輸入 devlog，選取 Snippet 建議並按 Tab 就能展開。如果沒有出現建議，可以按 Ctrl+Space
按 Ctrl+Shift+P
搜尋 Snippets: Configure Snippets
選擇 markdown.json
加入以下內容：
```json
{
  "開發紀錄": {
    "prefix": "devlog",
    "body": [
      "## 開發紀錄",
      "日期：$CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE",
      "時間：$CURRENT_HOUR:$CURRENT_MINUTE",
      "",
      "### 今日完成",
      "- $1",
      "",
      "### 遇到的問題",
      "- $2",
      "",
      "### 待辦事項",
      "- $3"
    ],
    "description": "快速插入開發紀錄模板"
  }
}
```
3.基礎文法
# 一級標題(最大)
## 二級標題
### 三級標題

- [x] 打勾
- [ ] 沒打勾

*斜體*
**粗體**
***斜體+粗體***

- 無序清單(-*效果相同)
* 無序清單(-*效果相同)
  
1. 有序清單
2. 有序清單

文字有超連結：反白文字後，貼上超連結即可 [youtube](https://www.youtube.com/)
文字能連到其他.md檔：[Python 筆記](Python.md)
左側要連結的檔案 右鍵 > 複製相對路徑，貼到()內即可

4.快捷鍵
Ctrl+Shift+V md預覽功能
Ctrl+Shift+F 全域搜尋

5.插件類
- Chinese (Traditional) Language Pack for Visual Studio Code  v1.131.2026090407
繁體中文介面

- Markdown All in One
根據 #、## 標題建立可點擊的目錄
快速勾選 [x] 或取消勾選

快捷鍵	功能
Ctrl+B	粗體
Ctrl+I	斜體
Alt+S	刪除線
Alt+C	勾選／取消工作清單
Ctrl+Shift+]	提升標題層級
Ctrl+Shift+[	降低標題層級
Ctrl+Shift+V	Markdown 預覽
Ctrl+K 再按 V	側邊預覽

- Markdown Preview Enhence
自動正常換行
Ctrl+Shift+V 會開新視窗預覽

- Markdown PDF
一鍵轉PDF工具
