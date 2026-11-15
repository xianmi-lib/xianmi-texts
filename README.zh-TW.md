# 顯密文庫 · 公開文本倉（xianmi-texts）

**語言 / Language**：[简体中文](README.md) | 繁體中文

[顯密文庫](https://www.xianmi.co/zh-tw/) 的公開文本倉庫，作為社群協作入口，從少到多逐步開放。

**首發收錄：公有領域佛典與古德著述（2,029 篇/側，簡繁雙版鏡像）**，後續將逐步開放更多部類。

## 首發內容（六組）

| 組 | 內容 | 篇數/側 |
| --- | --- | --- |
| 阿含部 | 雜阿含經（劉宋·求那跋陀羅譯）、長阿含經（後秦·佛陀耶舍等譯） | 1,385 |
| 漢傳經本與注疏 | 淨土、天台、華嚴三系經本與古德注疏（曹魏至清，帶大正藏編號核驗） | 222 |
| 華嚴三譯 | 六十華嚴（東晉·佛馱跋陀羅譯）、八十華嚴（唐·實叉難陀譯）、四十華嚴（唐·般若譯） | 36 |
| 僧傳史籍 | 高僧傳系（梁·慧皎等）、居士傳（清·彭際清）、隋唐居士文集 | 242 |
| 禪宗典籍 | 經、論、文集、語錄、燈錄與觀音經疏 | 111 |
| 其他古典 | 安士全書、了凡四訓、地藏系經典、金剛經六譯、穢跡經典 | 33 |

## 目錄結構

```
zh-cn/   簡體（路徑與顯密文庫主站一一對應）
zh-tw/   繁體（與簡體鏡像同構）
```

檔案為 Markdown（含 Astro Starlight 元件語法的頁面原樣保留），各欄目附索引頁。

## 簡繁語料與鏡像說明

簡體與繁體內容在上游**分別維護**，本倉按相同路徑逐位元組鏡像，不以簡體重新產生繁體。繁體主要來自人工審核的 2021 mdx 繁體底本；僅少數缺篇由 OpenCC（s2tw 台灣正體）自轉並附勘誤規則。任一側的錯字都可透過 PR 修正，維護者會回植到對應上游檔案（詳見 [CONTRIBUTING](CONTRIBUTING.zh-TW.md)）。

## 許可與版權（License）

<a href="https://creativecommons.org/publicdomain/zero/1.0/deed.zh-hant"><img src="images/cc0.png" alt="CC0 1.0 公有領域貢獻" width="88" height="31"></a>

- 本倉收錄文本均為**公有領域**（public domain）典籍：古代譯本、古代注疏、僧傳與文集，可自由使用，無任何限制。
- 本站的**整理、校勘與內容提要**等加工成果以 [CC0 1.0 Universal](LICENSE) 釋出，同樣可自由使用（含商用），無需署名。
- 第三方權利：若內容涉及您的權利，請透過 <https://www.xianmi.co/zh-tw/contribute/> 與我們聯繫，我們會在核實後盡快處理。

## English Summary

**xianmi-texts** is the public text repository of [Xianmi Library](https://www.xianmi.co/) (显密文库), a free Chinese Buddhist digital library. Debut collection: public-domain Buddhist canon and classical commentarial works — 2,029 texts per side, mirrored in Simplified (`zh-cn/`) and Traditional (`zh-tw/`) Chinese. All included texts are in the public domain; our editorial layer (organization, collation, synopses) is released under [CC0 1.0](LICENSE). Both sides are maintained separately upstream and mirrored byte-for-byte; only a small subset of Traditional files is machine-converted via OpenCC with errata rules. PRs may target either side. See the Chinese text above for details, or open an issue.
