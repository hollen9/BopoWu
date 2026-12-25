# BopoWu · 善解注音預選

BopoWu 是搭配 GboardWu 的 Morphe 補丁。善解會依注音調整 Gboard 首選，按空白送出，也會在本機記住手動改選的同音詞。

## 手機安裝

1. 在 Morphe Manager 的 Sources 選擇 ＋ → Remote，加入下方的 BopoWu 網址，再加入 [GboardWu](https://github.com/jasonwu1994/Gboard-patches)。
2. 開啟 Expert Mode，選擇[兩個來源都支援的原版 Gboard APK](patches-list.json)，在兩個分頁分別勾選 BopoWu 與所需的 GboardWu 補丁。
3. 按一次 Patch。若要更新已安裝的 GboardWu，請沿用原本的 Package Rename 設定與簽章金鑰。Android 也會檢查版本號。
4. 開啟繁體中文（台灣）注音，待模型載入後試打「ㄐㄧˋㄐㄧˋ」。候選列可改選，按空白直接送出第一個候選。

```text
https://github.com/hollen9/BopoWu
```

[直接加入 Morphe](https://morphe.software/add-source?github=hollen9/BopoWu) · [遠端來源 JSON](https://raw.githubusercontent.com/hollen9/BopoWu/main/patches-bundle.json) · [版本與 SHA-256](https://github.com/hollen9/BopoWu/releases/latest)

## 相容性與學習

限 ARM64 繁體中文注音。輸入 2 至 24 個完整注音音節時，善解會在前 48 個原生候選中尋找等長結果。模型載入中、推論超過 350 毫秒或無匹配時，沿用 Gboard 的首選。手動改選同音詞可影響往後的預選。學習紀錄存於輸入法的私有空間。Gboard 保有個人字典捷徑與英文補全。

Morphe 會檢查來源更新。新版補丁需重新套用至相容 APK 並安裝。每次發布包含上游提交、版本和補丁校驗碼。解碼器介面變動需重新驗證。

## 來源與授權

使用 [善解](https://github.com/Nanako0129/BopoMola) 的核心、離線詞庫與模型。整合程式加入 Android ARM64、JNI 及候選排序與學習支援。核心依 Apache-2.0 提供。各項資料與模型依其個別授權散布，完整授權與署名收錄於補丁內 `bopowu/data.zip` 的 `LICENSE` 和 `LICENSES/data.md`。
