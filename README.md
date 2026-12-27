# 零界協議

一座停電的城市，只剩一台能穿越電網的維修機器人。先在分岔的管線間找回三枚能源，接通電源，再用最後 32 步離開封鎖區。這是一款單人、俯視、逐格移動的 2D 迷宮遊戲。

## 作品連結
- [GitHub 儲存庫](https://github.com/kuanlingc73-netizen/ZeroProtocol-UE5)
- [UE 原始專案下載 ZIP](https://github.com/kuanlingc73-netizen/ZeroProtocol-UE5/archive/refs/heads/main.zip)
- 展示影片｜待翎翎本人實錄 2–4 分鐘。請在此以 Notion /video 上傳或嵌入可公開觀看的影片，發佈後用未登入視窗檢查播放。

## 如何開始
使用 Windows 版 Unreal Engine 5.8.4，解壓後開啟 NeonRelay.uproject，載入 /Game/Grid，按 Play 後點一下遊戲畫面。建議使用 16:9 獨立視窗。編輯器的空場景須按 Play 才會繪製遊戲。專案內部檔名沿用 NeonRelay。UE 內建 Python Script Plugin 僅在編輯器啟用，遊戲邏輯為 Blueprint，無額外付費套件或 C++ 編譯需求。

W、A、S、D 各按一下向上、左、下、右移一格。E 啟動粉紅站。R 重開當關，通關後按 R 回到第一關。

## 兩個 Level，三種任務
1. Grid 電網重啟｜走過三枚金色能源，每枚只計一次，左側顯示進度。
2. Grid 送電｜攜帶全部能源站到粉紅 S 按 E，看到供電完成後走到 G，切換地圖。
3. Escape 封鎖區｜32 步內到 G。撞牆不扣步數。耗盡會顯示訊號中斷，抵達則顯示兩區完成。

## 技術與代表性 Blueprint
在 Content 開啟 HUD_Grid 的 EventGraph，搜尋 Relay 或 Power。ReceiveDrawHUD 透過 WasInputKeyJustPressed 取得輸入。每列 11 格，垂直移動加減 11，水平加減 1。GetSubstring 讀取 NextCell，牆壁 # 會阻止 Cell 更新。HUD 用 DrawTexture 疊加地圖、能源與角色，DrawText 顯示數字，依視窗長寬取較小縮放比。

能源格 14、40、56 各將一個 Charge 變數設成 1。Power 等於 ChargeA、ChargeB、ChargeC 的總和，所以反覆踏同一格無法累計。Branch 同時檢查 E、Cell 等於 20、Power 等於 3，才將 Relay 設成 1。Relay 已啟動且 Cell 等於 64 時，OpenLevel 載入 Escape。GM_Escape 改用 HUD_Escape，只有有效位移才扣 Budget。先判定抵達再判定步數，最後一步仍可成功。

## 實測與除錯
- UE 5.8.4 命令列建立兩張地圖並編譯兩份 HUD，均無錯誤節點。用 UnrealEditor -game 啟動，實際鍵盤操作驗證 3/3、E 送電、G 換關、耗盡失敗、R 重試、28 步抵達、結算後 R 回 Grid。測試節錄見 TestLog.txt。
- 初版按鍵未見移動日誌。改用鍵名直接指定 Key 並即時寫入日誌，確認 S 依序走到 23、34、45、56。修正能源數字位置與重玩鍵。
- 廣度優先搜尋得第二關最短 28 步，原 26 步無解，調整為 32。初次貼圖匯入殘留本機路徑，直接改唯讀欄位失敗，測試中的檔案也被鎖定，改在獨立目錄用傳統貼圖匯入後重查。
- 測試中桌面連線曾中斷，重連後完成實玩。日誌顯示部分轉場會連載同一張地圖兩次，最終地圖與進度正確。未驗證封裝執行檔、其他電腦或編輯器內嵌 Play。

## 製作分工與素材
翎翎提供課程需求、指定使用本機 UE5 並確認命名方向。本人實玩錄影、口頭講解與最終檢核尚待完成。ChatGPT / Codex 負責迷宮設計、繪製介面和圖塊、使用 UE Editor Python 生成可編輯的 Blueprint、整合關卡、操作測試及撰寫文件。採用的素材為程式繪製的原創幾何圖與文字，使用 Windows 微軟正黑體繪入貼圖、UE 內建 HUD 字型，未附字型檔。無外部角色、音樂或下載素材。

## 影片實玩順序（約 3 分鐘）
- 0:00–0:20 展示標題、玩法與三個目標。
- 0:20–1:10 逐鍵輸入 SSSS、WWWWDD、SSDDWWDDDDSSAA，停下展示 3/3。DDWW 到 S，按 E，再 SSSS 到 G。
- 1:10–1:50 示範撞牆，左右來回耗盡步數，按 R。再走 DD SS AA SS DDDDDD WW AA WW DDDD SSSS，展示完成訊息並按 R。
- 1:50–2:50 開啟 HUD_Grid 事件圖，說明能源去重、送電判定與 OpenLevel。說明 AI 協助範圍與實際測試結果。

