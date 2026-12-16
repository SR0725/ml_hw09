# HW08 字體與變形展示

本專案以 [Morphing 課程範本](https://github.com/selinaphantom/Morphing/tree/fe4f711e7732c618a1ca39155b9b49c0171b02e0)展示硬筆 YuTingScrawlII-Regular 1.100 與毛筆 YuTingInkSoft-Regular 1.112。首頁使用相對路徑載入兩款字型和 19 頁字稿。透過靜態 HTTP 伺服器開啟 index.html。啟用 [GSAP 與 MorphSVGPlugin](https://gsap.com/standard-license/) 的變形動畫，保留套件內原始標示。

## 字稿與限制

本作有 AI 協作及程式重建，並非全數逐字親寫。兩款各有「雨、停、的、我、永、心」六字原始樣本。作業內五個不同字共六格使用整字採樣，「停」未列入，「永」跨稿紙重複。其餘字形使用中線、部件或設計線稿。每款 1,693 格，1,603 個不同字元。

為配合動畫，86 格做過分段，包含硬筆口部 75 格、毛筆雨部 10 格及毛筆「的」1 格。採用半鋒勻筆字形，未換用「的」的獨立八筆樣稿。變形路徑等數只供配對，無法驗證每一真實筆畫獨立、實際筆畫數或筆順。毛筆 SVG 的中央 300 格與網站展示卡片是兩個不同範圍。詳見 [展示說明](HW08.md)。

## 資料來源與授權狀態

2026-12-16 以漢字中線及手寫樣本重建筆形、連筆、字面及輪廓，延長部分筆鋒、調整毛筆粗細和間距，輸出字型和分段 SVG。原先字型包內的「親筆雙款」是系列名稱。以下比對造字前的中線輸入，無法據此證明成品筆順。

- [Make Me a Hanzi](https://github.com/skishore/makemeahanzi/tree/bddc96d41bef78427ed0e034e9f7e31d71fd1b92) 的 graphics.txt。依 [COPYING](https://github.com/skishore/makemeahanzi/blob/bddc96d41bef78427ed0e034e9f7e31d71fd1b92/COPYING) 該資料標示文鼎公眾授權書。
- [AnimCJK](https://github.com/parsimonhi/animCJK/tree/5bcfadee2ecdea8f87bea22fef6985017b116191) 的 graphicsJa.txt、graphicsZhHans.txt、graphicsZhHant.txt。依 [COPYING](https://github.com/parsimonhi/animCJK/blob/5bcfadee2ecdea8f87bea22fef6985017b116191/licenses/COPYING.txt) 此類 graphics 資料標示文鼎公眾授權書。

兩款 TTF 標示 Arphic Public License。保留 [英文授權](licenses/english/ARPHICPL.TXT)、[中文授權](licenses/zh_TW/ARPHICPL.TXT)、[Make Me a Hanzi 聲明](licenses/MakeMeAHanzi-COPYING.txt)及 [AnimCJK 聲明](licenses/AnimCJK-COPYING.txt)。這裡未主張整份專案適用同一授權。完整權利鏈與各檔修改聲明仍需核實，未取得可確認的 SIL Open Font License 再授權依據。

請從能區分大小寫的環境處理 font_dataset，避免原名字稿互相覆蓋。

## 網頁展示用字型

2026-12-16 由本倉庫兩款完整 TTF 各取首頁詩文及題字的 108 個字元，另製同名 WOFF2，字型內部名稱加上 Preview。保留原字形輪廓、字寬及文鼎公眾授權資訊，來源與限制同上。試排用字若變動，須重新製作網頁字型。瀏覽器無法載入 WOFF2 時會嘗試完整 TTF。

題字配對另存為同版資料夾中的 showcase.json，取自原始分頁。字卡仍以原始分頁及字稿為準。
