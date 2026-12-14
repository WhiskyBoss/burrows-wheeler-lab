# BWT 壓縮管線實驗室 Burrows–Wheeler Lab

重現 bzip2 核心管線的教學網站，單一自包含 `index.html`，零外部相依。

## 功能
- BWT：倍增法後綴陣列 O(n log n)（哨兵符號、primary index），LF-mapping 逆變換
- 短輸入顯示完整旋轉矩陣（高亮 primary 列與最後一欄 L）
- MTF（move-to-front）→ RLE（bzip2 式 RUNA/RUNB 二進位零串編碼 + EOB）→ canonical Huffman 熵編碼
- 每階段資料預覽與 0 階熵變化（條圖 + canvas 圖），Huffman 編碼表與 Kraft 和驗證
- 完整逆向解碼驗證無損；壓縮率含標頭大小示意估算
- 英文/中文/DNA/隨機範例，UTF-8 位元組處理

## 免責聲明
非營利教育用途之教學模型，所有運算皆在瀏覽器本機執行，不蒐集任何資料。管線為 bzip2 原理的教學重現（單一區塊、單一 Huffman 表），與 bzip2 檔案格式不相容；標頭大小為示意估算。作者不對使用本頁造成的任何損失負責。
