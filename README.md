# 小朋友練習樂園

給國小低年級孩子的互動練習網頁，以平板直立操作為主。

網址：https://ethantsui.github.io/kids-practice/

| 練習 | 資料夾 | 內容 |
|---|---|---|
| [小熊摘星星](https://ethantsui.github.io/kids-practice/bear-math/) | `bear-math/` | 0～10 加減法心算、錯題本（答錯或想比較久）、每日練習與學習紀錄 |

## 新增練習

1. 建立新資料夾，放入 `index.html` 和 `icon-180.png`。
2. 在根目錄的 `index.html` 加上一張卡片，並更新上方表格。
3. 所有練習共用同一個網域的 `localStorage`，每個練習請使用自己專屬的 key，也不要呼叫 `localStorage.clear()`。
4. 孩子會看到的文字使用 `Bpmf Huninn`（注音粉圓）字型顯示注音；破音字與「一、不」變調在 `bear-math/index.html` 的 `ZHUYIN_READINGS` 指定。`Bpmf Huninn` 必須排在 `font-family` 第一位，否則 Safari 不會顯示破音字的注音。

學習紀錄只存在使用者的瀏覽器裡，不會上傳。
