# 陣法・紅藍對戰

中國戰略思想史課堂用的紅藍對抗遊戲。兩軍各有左、中、右三軍，雙方同時、秘密下令；正面打得退、打不垮，要從側面或背後才能擊潰。

## 入口

- 首頁（可以一個人對電腦試玩）：https://op06dhans-eng.github.io/20261203-Formation/
- 老師開房間：在首頁按「老師：開新房間」，畫面會出現紅軍、藍軍、投影畫面三個條碼。
- 學生：掃自己隊伍的條碼，或在首頁輸入房號加入。

## 測試用固定房號

- 老師：https://op06dhans-eng.github.io/20261203-Formation/?role=ref&room=TEST
- 藍軍：https://op06dhans-eng.github.io/20261203-Formation/?role=blue&room=TEST
- 紅軍：https://op06dhans-eng.github.io/20261203-Formation/?role=red&room=TEST
- 投影：https://op06dhans-eng.github.io/20261203-Formation/?role=screen&room=TEST

## 指揮方式

古代戰場沒有無線電，主將只能靠金鼓和旗幟傳令，而且人只會在三軍當中的某一軍，所以遊戲故意不讓玩家每回合同時指揮三軍。

- 主將親率（預設）：主將所在的一軍可以直接下令，另有一面旗再指揮一軍，第三軍照事先交代的方案行動。
- 金鼓一旗：只有一面旗，其餘兩軍只聽金鼓。
- 自由指揮：每回合三軍都能下令，熟悉操作或對照用。

## 檔案

- `index.html`：整個遊戲（規則、平面與立體戰場、電腦對手、老師頁、學生頁、投影頁）。
- `config.js`：Firebase 連線設定，資料存在 `hong/ZF2_房號`。
