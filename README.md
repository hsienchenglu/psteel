# psteel — 管支撐鋼構分析（研究用）

讀入 pstress（https://hsienchenglu.github.io/pstress/）匯出的支撐反力檔 `*_reactions.json`，在選定的 NODE 建 U 型（吊掛）或倒 U 型（門型）支架，可加隅撐；用 3D 構架分析，依 **內政部 99 年「鋼結構容許應力設計法」** 或 **AISC 360-16 ASD** 檢核應力比，並算出支撐勁度與柱腳反力。

- 網頁版：https://hsienchenglu.github.io/psteel/
- 計算程式在瀏覽器內執行（Pyodide），資料不會上傳。
- 研究用簡易程式，不是正式設計計算；接頭、柱腳板、錨栓、基礎沒有設計。
