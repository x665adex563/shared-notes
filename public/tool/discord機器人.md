2026 11 15 created

用 Github Actions 固定頻率自動執行 monitor.py，抓到最新消息後，透過 discord 機器人發送到指定頻道 

## 說明
### Github Actions(每小時自動啟動)
-> monitor.py(執行程式)、config.yml(決定去哪個網站、通知哪個頻道)、seen.json(紀錄已看過的公告，避免重複通知)
-> 有新公告：Discord Bot 發送通知 -> 更新 seen.json
-> 沒有新公告：結束

### 分工
Github 負責執行程式。建立 Github Actions 工作流程、設定 DISCORD_BOT_TOKEN 這個 Secret，讓程式有權限使用 Bot

Discord 負責接收通知。建立 Discord Bot、邀請進入伺服器(給他查看頻道、發送訊息的權限)，再把目標頻道ID填入 config.yml

*兩者透過 Discord API 互動，不須另外架設伺服器，也不用在背景執行 Discord Bot
GitHub Actions 每次都會拜訪官方網站，但只有發現新公告時，才會透過 Discord Bot 發送訊息*

## 設定流程
1.建立 discord-news-monitor 程式

- 其中 config.yml 內需要的 discord 指定頻道的 ID (使用者設定>開發人員>開發者模式打勾。對頻道右鍵就有複製頻道ID了)

2.進入[discord portal](https://discord.com/developers/applications)(管 BOT 的頁面)
應用程式 > 新增應用程式 (輸入 NEWS-BOT 建立) > 點進 NEWS-BOT (設定下面兩個東西)

- 把機器人加入指定 discord 伺服器
Oauth2 > OAuth2 URL產生器 (勾選 bot > 機器人權限 勾選檢視頻道、傳送訊息 > 選擇公會安裝) > 複製 URL 後，貼到空白分頁進入邀請(選擇自己要的伺服器加入)

- 取得機器人的 Token，給 Github Actions 使用
機器人 > 機器人權限 (勾選 檢視頻道、傳送訊息) > 移上去重設權杖(或 複製現有的權杖)

3.設定 Github Secret (讓 Github Actions 執行 python 時，能使用 BOT 身分呼叫 Discord API)
在 Github 設定 Settings > Secrets and variables > Actions > New repository secret(填 DISCORD_BOT_TOKEN 和剛剛複製的 token)

4.Github 上面那排的 Actions > Discord News Monitor > Run workflow（選擇 main 分支）> 執行
(首次執行只記錄現有公告，不發送通知；之後有新公告才通知。)
