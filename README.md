# 月光織夢 · Winterlight

一顆可以轉動、搖雪，還能刻上名字的 3D 聖誕水晶球。把雪地小屋轉到喜歡的角度，點亮極光，再把這一幕送給想念的人。

**[打開水晶球](https://owenlu0125.github.io/winterlight/)**　·　[試看玫瑰色的「聖誕快樂」](https://owenlu0125.github.io/winterlight/#to=%E8%81%96%E8%AA%95%E5%BF%AB%E6%A8%82&gem=rose)

## 做一顆送給朋友

1. 點左上角的禮物圖示，輸入名字或一句祝福，最多 10 個字。
2. 選擇海藍、玫瑰、松綠或紫晶，即時預覽底座刻字和珠飾。
3. 點「複製專屬連結」分享給朋友。對方打開連結就能看到你選的版本，無須登入。

刻字和配色保存在網址的 `#` 後面。任何拿到連結的人都能看到刻字，建議用暱稱或祝福語。

## 互動方式

| 想做的事 | 手機或滑鼠 | 鍵盤 |
| --- | --- | --- |
| 轉動水晶球 | 左右拖曳，或點「旋轉」自動轉動 | `←` / `→` |
| 揚起雪花 | 輕點球面或「搖一搖」 | 空白鍵 |
| 回到正面 | 拖曳調整角度 | `Home` |

點「極光」切換夜空效果。想留下這一幕，點右上角的相機即可下載 PNG 紀念照。

## 在本機執行

場景使用 Three.js 和 WebGL 即時繪製。網頁樣式、程式與素材都包含在 [`index.html`](./index.html) 中，無須安裝前端套件或建置。

若已安裝 Git 和 Python 3，可用以下指令啟動本機預覽。

```sh
git clone https://github.com/OwenLu0125/winterlight.git
cd winterlight
python3 -m http.server 8000 --bind 127.0.0.1
```

用支援 WebGL 的瀏覽器開啟 [本機預覽](http://127.0.0.1:8000/)。正式版由 [GitHub Pages](https://owenlu0125.github.io/winterlight/) 提供。
