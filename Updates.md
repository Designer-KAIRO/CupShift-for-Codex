# CupShift v0.4.0 · Codex 剩余额度 / Remaining Codex limits

[简体中文](#zh-cn) · [繁體中文](#zh-tw) · [English](#en)

**[下载 Windows x64 · Download ZIP](https://github.com/Designer-KAIRO/CupShift-for-Codex/releases/download/v0.4.0/CupShift-Windows-x64.zip)** · [SHA-256](https://github.com/Designer-KAIRO/CupShift-for-Codex/releases/download/v0.4.0/SHA256SUMS.txt)

Windows 10 / 11 x64 · .NET Framework 4.8 · Microsoft Edge WebView2 Runtime · 未签名 / 未簽署 / Unsigned

<a id="zh-cn"></a>

## 单击杯子，看看 Codex 还剩多少额度

我把 Codex 放在副屏。碰上版本更新提示，平时看额度的入口有时会被挡住。准备开一个长任务时，我想在主屏瞄一眼就知道还剩多少，于是把额度放到了杯子的等级条下方。

![模拟演示，左图每周剩余 68%，右图 5 小时剩余 36%、每周剩余 72%](quota.png)

*图中额度和等级为模拟数据。*

**橙色是经验，绿色是剩余额度。** 只有周额度时，它占满一行。同时有两个周期时，左边短条显示 **5 小时**，右边长条显示**每周**。每段的百分比单独计算。

单击额度条可刷新。右键杯子或托盘图标，展开 **Codex 剩余额度**，可查看各周期按本机时间显示的重置时间。

例如右图，5 小时还剩 36%，每周还剩 72%。即使周额度充足，也可能先用完 5 小时额度。两个百分比不能相加。

杯杯通过本机已登录的 Windows 版 Codex 查询账号额度，按实际返回的周期显示。打开菜单时查询，保持打开时约每分钟刷新。读不到数据会显示「暂不可用」，只有确认用完时才显示 0%。杯杯不把额度写入存档。

**从旧版升级**　右键托盘图标，选择「退出桌宠」。把 ZIP 完整解压到新文件夹，双击 `CupShift.exe`。原有设置、成长进度和游戏纪录会保留。旧快捷方式如指向原文件夹，请改到新版。

<a id="zh-tw"></a>

## 點一下杯子，看看 Codex 還剩多少額度

我把 Codex 放在副螢幕。遇到版本更新提示時，平常查看額度的入口有時會被擋住。開始一項長任務前，我想在主螢幕瞄一眼就知道還剩多少，於是把額度放在杯子的等級條下方。

![模擬示範，左圖每週剩餘 68%，右圖 5 小時剩餘 36%、每週剩餘 72%](quota-tw.png)

*圖中的額度和等級為模擬資料。*

**橘色是經驗值，綠色是剩餘額度。** 只有每週額度時會顯示一整條。同時有兩個週期時，左邊短條顯示 **5 小時**，右邊長條顯示**每週**。各段的百分比分開計算。

點選額度條即可重新整理。在杯子或系統匣圖示上按右鍵，展開 **Codex 剩餘額度**，就能查看各週期的重設時間，時間以電腦所在時區顯示。

以右圖為例，5 小時還剩 36%，每週還剩 72%。即使每週額度充足，也可能先用完 5 小時額度。兩個百分比不能相加。

杯杯透過本機已登入的 Windows 版 Codex 查詢帳號額度，依實際取得的週期顯示。開啟選單時查詢，持續開啟時約每分鐘更新。讀取失敗時顯示「暫時無法取得」，只有確認用完時才顯示 0%。杯杯不會將額度寫入存檔。

**從舊版升級**　在系統匣圖示上按右鍵，選擇「結束桌寵」。將 ZIP 完整解壓縮到新資料夾，按兩下 `CupShift.exe`。設定、成長進度和遊戲紀錄會保留。若舊捷徑指向原資料夾，請改為指向新版。

<a id="en"></a>

## Check your remaining Codex allowance with one click

I keep Codex on my second monitor. When an update prompt appears, it can cover the shortcut I use to check my limits. Before starting a long task, I want to see how much I have left without switching screens. Now I can click the cup on my main monitor.

![Example with 68% left for the week on the left and 36% for five hours plus 72% for the week on the right](quota-en.png)

*The previews use simulated limits and levels.*

**Orange shows XP. Green shows how much Codex usage you have left.** A weekly limit gets the full row. When both limits apply, the shorter bar on the left shows the **five-hour** allowance and the longer bar on the right shows the **weekly** allowance. Each has its own percentage.

Click the green row to refresh. Right-click the cup or its system tray icon and open **Codex remaining** to see when each limit resets in your local time.

In the example on the right, 36% remains in the five-hour window and 72% for the week. You can reach the five-hour limit while you still have weekly capacity. The two percentages do not add up to a total.

CupShift checks your signed-in account through the installed Codex client for Windows when you open the menu and about once a minute while it stays open. It shows only the windows Codex reports. An unsuccessful check displays “Unavailable”. Only a confirmed empty allowance shows 0%. CupShift keeps the figures in memory only.

**Upgrading**　Right-click the tray icon and choose **Quit CupShift**. Extract the entire ZIP into a new folder and run `CupShift.exe`. Your preferences, progress and high scores carry over. Update any shortcuts pointing to the previous folder.

---

[上一版 · v0.3.0 · 杯杯成长手册 / Level progress](https://github.com/Designer-KAIRO/CupShift-for-Codex/blob/v0.3.0/Updates.md)
