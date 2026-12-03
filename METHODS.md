# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、26 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。原圖的漢字、片假名、朱墨批註與句讀分別記錄。第 15 幅直式補拍批紙，第 17 至 19 幅為同一對開的不同翻紙狀態。影像錨定的版本保留各幅所見；閱讀 TXT 省去核實重複的共通正文，保留後幅新露出的字及異面批紙位置。

本機古籍 OCR 在 22 幅產生文字候選。第 4、26 幅未產生有效候選，第 19、20 幅採直接影像覆核；全部 26 幅均回原圖核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 26 canvases were inspected against the source images with AI assistance. Local historical OCR generated suggestions for 22 canvases. Frames 4 and 26 yielded no usable candidates, and frames 19 and 20 were handled through direct image review. All 26 canvases were reviewed against the source.The transcript distinguishes original characters, katakana, ink colors, marginalia and source stops. Frame 15 is a portrait detail of a tipped-in slip. Frames 17–19 expose different states of the same opening. The image-aligned text preserves visible evidence on each canvas; the reading text skips confirmed repeated body columns while retaining newly exposed text. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00004993) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00004993/manifest.json)
