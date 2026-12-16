2026 11 12 created

detarikizx線下版相關說明

## 開啟方式
把zip檔案解壓縮至此，執行 detarikizx.exe 即可開啟

## 更新方式
更新檔解壓縮後，把pack資料夾+home.json貼到以下路徑即可，
E:\1Download\_Game\防衛局\BepInEx\plugins\DetarikiOffline\mocks

## QA
1.執行 detarikizx.exe 後，出現 "需要執行安全性掃描"
開啟終端機，輸入code後，再次執行.exe檔案即可
 Unblock-File -LiteralPath "自己輸入資料夾位置\detarikizx.exe"

(移除 Windows 對下載檔案附加的網際網路來源封鎖標記（Mark of the Web），並不是關閉防毒軟體)

2.更換檔案路徑
若您將遊戲資料夾 移動至其他位置，請在啟動前執行以下步驟：
1.進入路徑：\BepInEx\config\
2.刪除檔案：local.detarikizx.offline.cfg
3.重新啟動遊戲即可。
