# 零界協議

一座停電的城市，只剩一台能穿越電網的維修機器人。先在分岔的管線間找回三枚能源，接通電源，再用最後 32 步離開封鎖區。這是一款單人、俯視、逐格移動的 2D 迷宮遊戲。

## 作品連結
- [GitHub 儲存庫](https://github.com/kuanlingc73-netizen/ZeroProtocol-UE5)
- [UE 原始專案下載 ZIP](https://github.com/kuanlingc73-netizen/ZeroProtocol-UE5/archive/refs/heads/main.zip)

## 如何開始
使用 Windows 版 Unreal Engine 5.8.4，解壓後開啟 NeonRelay.uproject，載入 /Game/Grid，按 Play 後點一下遊戲畫面。建議使用 16:9 獨立視窗。編輯器的空場景須按 Play 才會繪製遊戲。專案內部檔名沿用 NeonRelay。UE 內建 Python Script Plugin 僅在編輯器啟用，遊戲邏輯為 Blueprint。

W、A、S、D 各按一下向上、左、下、右移一格。E 啟動粉紅站。R 重開當關，通關後按 R 回到第一關。

## 兩個 Level，三種任務
1. Grid 電網重啟｜走過三枚金色能源，每枚只計一次，左側顯示進度。
2. Grid 送電｜攜帶全部能源站到粉紅 S 按 E，看到供電完成後走到 G，切換地圖。
3. Escape 封鎖區｜32 步內到 G。撞牆不扣步數。耗盡會顯示訊號中斷，抵達則顯示兩區完成。

## 技術與測試
HUD_Grid 的 EventGraph 以格子編號判定移動與牆壁碰撞，分別記錄三枚能源，避免重複計數。集滿後在 S 站按 E 啟動供電，抵達 G 時由 OpenLevel 載入 Escape。HUD_Escape 只在有效移動時扣除步數。兩關均以 DrawTexture 和 DrawText 顯示畫面與進度。

第二關最短路線需要 28 步，測試後將上限從 26 步調整為 32 步。已實測送電、轉場、失敗重試、通關與重玩。部分轉場會重複載入同一張地圖，最終進度正確。詳見[測試紀錄](TestLog.txt)。

## 製作分工、AI 使用與素材
作品需求與命名方向由本人提供。開發過程使用 ChatGPT／Codex 協助設計迷宮、繪製介面和圖塊、透過 UE Editor Python 生成可編輯的 Blueprint、整合關卡、操作測試及撰寫文件，以上成果均實際採用。

圖像為程式繪製的原創幾何圖形，文字使用微軟正黑體繪入貼圖及 UE 內建 HUD 字型，未附字型檔。未使用外部角色、音樂或下載素材。
