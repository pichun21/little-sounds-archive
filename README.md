# 🐾 毛孩聲音收藏館 Pet Sound Archive

> 把熟悉的聲音，收藏成永遠的日常。

呼嚕、喝水的咕嚕、做夢時的小小哼聲——這些每天都聽得到的聲音，總有一天會想再聽一次。
**毛孩聲音收藏館**讓你把毛孩的每一聲，收成一卷專屬的卡匣。

👉 **立即使用：[petsound.needtodeco.com](https://petsound.needtodeco.com)**　｜　← [回到作品集](https://pichun21.github.io)

![毛孩聲音收藏館](og.jpg)

## 功能

| | 功能 | 說明 |
|---|---|---|
| 🎙 | **錄製台** | 直接錄音，或上傳音檔、影片，裁出想留下的片段 |
| 📼 | **聲音卡匣** | 取名字、寫一句小故事，換上照片或自動聲紋封面，自訂外殼配色 |
| 🗄 | **收藏櫃** | 首頁立體卡匣圓環、卡匣陳列、木質抽屜，點開就能再聽一次 |
| 🌀 | **聲音年輪** | 每段聲音長成一圈年輪，由內而外記錄這一年 |
| 🕰 | **時光軸** | 依錄製日期排列，一路往回聽 |
| 🔬 | **聲音顯微鏡** | 頻譜與波形同步，可切換頻段、色階與慢速播放 |
| ✂️ | **拼貼工作室** | 挑選多段聲音排序串接，輸出 WAV 或分享影片 |
| 🖼 | **年度聲音特展** | 把一年的收藏辦成一場可分享的小特展 |
| 🔒 | **保險箱** | 一鍵完整備份與還原 |

另外可輸出卡匣海報、年輪圖、顯微鏡觀察紀錄等圖片，方便分享。

## 隱私

- 免註冊、免安裝，打開瀏覽器就能用
- **所有聲音與照片只存在你自己的裝置**（瀏覽器 IndexedDB），不上傳任何伺服器
- 不蒐集使用者資料；換手機或清除瀏覽器資料前，請先用「保險箱」備份

## 技術

- 純前端單頁網頁（HTML／CSS／JavaScript），無需建置
- Web Audio API、MediaRecorder、IndexedDB、Canvas
- PWA：可「加入主畫面」，支援離線使用
- 部署於 GitHub Pages

## 本機執行

```bash
git clone https://github.com/pichun21/little-sounds-archive.git
cd little-sounds-archive
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

> 錄音功能需在 HTTPS 或 localhost 下才能使用。

---

<p align="center">
  <a href="https://pichun21.github.io"><img src="need-to-deco-logo.png" alt="need to deco." width="120"></a>
</p>

<p align="center">
  由 <a href="https://pichun21.github.io"><b>need to deco.</b></a> 設計與製作<br>
  <a href="https://pichun21.github.io">← 回到作品集</a>　·　<a href="https://petsound.needtodeco.com">開啟網站</a>
</p>

<p align="center"><sub>© 2026 need to deco. All rights reserved.</sub></p>
