# HawXiYing Pets｜希的桌面動物

我是希！讓你家的毛孩或自己設計的角色跟著滑鼠跑。想直接玩？[下載 Mac 或 Windows 版](#download)，內建四隻動物，免登入、免裝 Muse。

## 一張照片，一句話

1. 在 Muse 附上寵物照或自創角色圖，貼上下面這段。如果沒有照片，也可以直接說你想要的動物和外觀。

   ```text
   https://github.com/hawxiying-commits/hawxiying-pets
   請照連結的規格，把我的附圖換成滑鼠旁的寵物，做好就直接套用，無法直接套用時提供 HawXiYing-Pet.png。
   ```

2. 儲存 Muse 給你的整張原圖。在 HawXiYing Pets 按「匯入我的動物」，預覽後按「套用到桌面」或「套用新設定」。不必自己切圖。

請只把有權使用、願意提供給 Muse 的照片附在對話中。照片不必上傳到 GitHub。這個流程需要 Muse 能讀取公開連結並產圖。若連結無法讀取，可直接貼上下方的製作規格。

## 給 Muse 的製作規格 · HawXiYing Pets

有參考圖時，以附圖的主角為準，保留毛色、斑紋、耳朵、尾巴和配件。沒有附圖時，依使用者的角色描述製作。只畫該角色，桌面程式會加上游標、愛心、睡眠符號與移動效果。

**只製作一張靜態透明 PNG，檔名固定為 `HawXiYing-Pet.png`。** 圖片為 1536 × 1024 像素，有真正的透明通道，三欄兩排，每格 512 × 512。六格畫同一角色的六個不同動作，保持外觀和比例一致，面向左方。

| 從左到右 | 第一格 | 第二格 | 第三格 |
| --- | --- | --- | --- |
| 上排 | 慢走，跨出一步 | 快跑，身體前傾 | 坐著打盹，閉眼低頭 |
| 下排 | 趴下熟睡 | 跳起來，腳離地 | 舉起前爪打招呼 |

每格一隻，完整置中，連尾巴在內寬高各不超過 448 像素，四邊各留至少 32 像素完全透明。不要加文字、外框、格線、陰影、底色或假透明棋盤格。請在交付前自行檢查六格都完整、動作順序正確、背景透明、沒有跨格，必要時重新排版。請保留原本的系統箭頭，替換跟在旁邊的寵物。若已獲使用者授權且能儲存到該電腦，請直接將通過檢查的圖片存到使用者的「下載項目」，同名時另存為 `HawXiYing-Pet (1).png`，依序遞增，不要覆蓋原圖。正在等候圖片的桌面程式會負責套用。若只能在對話交付，就提供可儲存的 `HawXiYing-Pet.png` 原檔，告訴使用者點「儲存」。不要宣稱已套用、安裝程式、變更系統設定或公開圖片。

<a id="download"></a>

## 下載 0.2.1 試用版

| 點選你的電腦版本 | 適用系統 | 下載後怎麼開 |
| --- | --- | --- |
| **[Mac 版（DMG）](https://github.com/hawxiying-commits/hawxiying-pets/releases/download/v0.2.1/HawXiYing-Pets-0.2.1-Mac.dmg)** | macOS 13 以上，Apple 晶片或 Intel | 打開 DMG，將 HawXiYing Pets 拖進「應用程式」，再從那裡開啟。 |
| **[Windows 版（ZIP）](https://github.com/hawxiying-commits/hawxiying-pets/releases/download/v0.2.1/HawXiYing-Pets-0.2.1-Windows-x64.zip)** | Windows 10 22H2 或 Windows 11，x64 | 對 ZIP 按右鍵，選「解壓縮全部」，再開啟資料夾裡的 `HawXiYing Pets.exe`。 |

> 更新前請先結束舊版。Mac 版僅有本機簽署，尚未經 Apple Developer ID 簽署與公證。Windows 版尚未簽章或在 Windows 實機測試。若系統阻擋開啟，請保留安全設定，先不要執行。

## 30 秒換一隻動物

1. 點左下角的動物，在預覽區移動滑鼠或點一下，看看牠的反應。
2. 按「看原尺寸」調整大小。想讓牠貼近箭頭，就把跟隨距離選成「靠近」。
3. 按「套用到桌面」。下次想換動物，挑好另一隻再按「套用新設定」。

動物跟在原本的指標旁，點選位置仍在箭頭尖端或手形的指尖。移快一點，牠就會跑。停 3 秒打盹，停滿 10 秒睡著，再動一下就跳醒。

### 匯入時遇到問題？

請選擇下載的 PNG 原檔，截圖會把底色一起存進去。Windows 已匯入過的話，按鈕會顯示「重新匯入圖片」。如果兩個動作黏在一起，可以在同一個 Muse 對話說「請依照剛才的規格檢查這張成品，保留角色和動作，修正後再給我可直接匯入的檔案」。

![Mac 操作畫面，左側挑選動物，右側調整大小和跟隨距離](docs/preview.png)

## 暫停、還原與移除

- **Mac**　點選單列的小腳印，可暫停、繼續或「停用並還原」。關閉設定視窗後仍會跟隨，回到主畫面按 ⌘Q 結束。
- **Windows**　把視窗最小化可繼續跟隨。左鍵點工作列右下角的水豚圖示開啟設定，右鍵可暫停、繼續或「停用並還原」。找不到時先展開隱藏圖示。按視窗的 × 會結束程式。

程式在本機處理滑鼠位置和按鍵狀態，不保存軌跡或上傳圖片。「我的動物」只保留最近一次成功匯入的副本，換圖不會修改原始檔。

- Mac 副本存放於 `~/Library/Application Support/HawXiYing Pets/custom.png`
- Windows 副本存放於 `%LOCALAPPDATA%\HawXiYing Pets\custom.png`

移除時，先結束程式，將 Mac App 移到垃圾桶或刪除 Windows 解壓縮後的資料夾。若也想移除自訂圖片，請另外刪除上方的副本。

[查看版本與檔案校驗碼](https://github.com/hawxiying-commits/hawxiying-pets/releases/tag/v0.2.1) · [回報使用問題](https://github.com/hawxiying-commits/hawxiying-pets/issues)

GitHub 自動產生的「Source code」壓縮檔只包含說明與圖片。要使用程式，請點本頁上方的 Mac 或 Windows 下載連結。
