# 協作指南（Contributing）

**語言 / Language**：[简体中文](CONTRIBUTING.md) | 繁體中文

感謝參與顯密文庫公開文本倉的勘誤協作。

## 提 PR 前請讀

- **按對應底本選擇 `zh-cn` 或 `zh-tw`**：簡繁在上游分別維護，本倉按路徑鏡像，不要求只改簡體。若同一內容需要雙側同步，請在 PR 說明兩側對應檔案；少數 OpenCC 自轉篇目的轉換與勘誤由維護者處理，貢獻者無需自行執行轉換管線。
- PR 請寫明：文件路徑、原文位置、修改依據（底本/刻本/出處連結優先）。
- 不接受大規模機器改寫類 PR（重排、批量標點轉換等）；此類需求請先開 issue 討論。

## 維護者注意：PR 合併後必須回植上游內容源（關鍵閉環）

本倉內容不是在此直接維護的：文章正文維護於上游內容源，本倉由其定期發佈。**若合併的 PR 改動未回植上游內容源，下次發佈會把本倉的改動覆蓋掉。**

正確流程：

1. 在本倉合併社群 PR；
2. 維護方把 PR 改動回植到上游內容源的對應檔案，並完成上游驗證；
3. 由維護方重新發佈到本倉，使兩側一致。

請勿只在本倉改動而不回植——此類改動會在下次發佈時遺失。

## 認領與聯繫

- 版權/權利相關：見 [README](README.zh-TW.md) 許可節，走 <https://www.xianmi.co/zh-tw/contribute/>。
- 其他問題：開 issue。

## English Summary

Contributions: PRs may target `zh-cn` or `zh-tw` with the corresponding source evidence. Both sides are maintained separately upstream and mirrored here; only a small subset of Traditional files is machine-converted via OpenCC plus errata rules, which maintainers handle. Maintainers: after merging a community PR, the change **must be back-ported to the upstream content source** before the next publication, otherwise it will be overwritten by the next publish. Details are in the Chinese text above.
