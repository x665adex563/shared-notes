2026 07 15 created in Discord (railss)
2026 11 15 moved from Discord (railss)

windows系統的cmd設定

windows 的 cmd setup
0.安裝 git 功能，選擇 Git for Windows/x64 Setup. 安裝
https://git-scm.com/install/windows


1.安裝 windows powershell (好看一點的cmd)，移下來找 PowerShell-7.6.3-win-x64.msi 下載後安裝
https://learn.microsoft.com/zh-tw/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.6

2.安裝 Windows Terminal
winget install --id Microsoft.WindowsTerminal -e

搜尋 Windows Terminal 找到 Windows PowerShell 開啟後，對工作列的這個程式點右鍵，然後對終端機點右鍵 > 釘選到開始畫面
 (之後cmd都用這個開啟)，開啟後輸入
$PSVersionTable.PSVersion 檢查版本為 7 (沒找到的話就搜尋 pwsh.exe 打開 pwsh.exe 就是了)

> 3.安裝 oh-my-posh (美化 剛剛載好的cmd)
> 確認版本 winget --version
> 安裝 winget install JanDeDobbeleer.OhMyPosh
> 確認版本 oh-my-posh version
> 
> Windows 安全性 → 病毒與威脅防護 → 勒索軟體防護 → 管理勒索軟體防護 → 允許應用程式通過受控資料夾存取 → 把 pwsh.exe 允許
> 
> #建立 PowerShell Profile
> mkdir (Split-Path $PROFILE) -Force
> notepad $PROFILE
> 
> #貼入這一行
> oh-my-posh init pwsh | Invoke-Expression
> 
> #重新載入 Profile
> . $PROFILE

4.安裝 Nerd Font (防止錯誤符號)
在 PowerShell 輸入 oh-my-posh font install meslo
Ctrl + Shift + P 後，輸入 Open Settings，進去後右手邊嚕到最下面找 PowerShell > 外觀 > 文字 > 字體改成 MesloLGM Nerd Font
