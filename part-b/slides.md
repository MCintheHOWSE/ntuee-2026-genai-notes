# Part B｜簡報重點（專業班）

來源：`Part B 簡報 （AI_Agent）.pdf`（約 59 頁）  
標題：AI Agent｜台大電子計算機訓練班

> 免責：AI Agent 是被廣泛使用的詞，本課定義不一定和其他文章相同。

---

## 平常使用 AI vs AI Agent

| | 平常用 LLM | AI Agent |
|--|------------|----------|
| 輸入 | 明確指令 | 較長遠的**目標** |
| 行為 | 一個口令一個動作 | 自己想辦法、多步驟、靈活調整 |
| 例子 | 「把 AI Agent 翻成中文」 | 「解決某個研究問題」 |

Agent 需要：假設 → 實驗 → 分析…等多步驟能力。

---

## 核心圖：Goal / Action / Observation

```
        Goal（目標）
           ↓
     Observation（觀察／現況）
           ↓
        Action（行動）
           ↓
     與環境互動 → 新的 Observation
           ↓
     目標達成？ → 否：繼續；是：結束
```

### AlphaGo 對照
- Goal：贏棋
- Action：落子（如 5-5）
- Observation：棋盤盤面  
（這也是 RL 常見開場；但本課重點不是為每任務重訓 RL）

### 用 LLM 直接當 Agent
- Goal／Observation 用文字描述餵給 LLM
- LLM 文字接龍產出 Action（可再轉成實際動作）
- **倚靠語言模型現有能力**，不是新發明另一套魔法

> 請注意：本課中**沒有任何模型被訓練**。

### LLM Agent vs Typical Agent
| | Typical Agent | LLM Agent |
|--|---------------|-----------|
| 行為空間 | 事先設定、有限 | 近乎無限可能 |
| 例子 | 棋盤 19×19 落子 | 可用工具、寫程式、上網 |
| 回饋 | 常是粗糙 reward（如 -1） | 可吃到更豐富的錯誤資訊（如 compile error 內容）

---

## 應用例子

### 1. AI 村民虛擬村莊
- 論文脈絡：Generative Agents（虛擬小鎮）
- 每個 NPC 是一顆 LLM
- Goal：辦派對、準備考試…
- Observation：看到誰在做什麼、幾點了…
- Action：例如凌晨三點 → getting ready for bed

### 2. 讓 AI 使用電腦
- Computer Use／Operator
- Goal：訂披薩、網購…
- Observation：螢幕畫面
- Action：滑鼠點哪、鍵盤打什麼
- 相關研究：World of Bits、WebArena、Mind2Web、VisualWebArena

### 3. 用 AI 寫 code
- Goal：過 Strong Baseline／前兩名…
- Observation：目前程式、分數、排名
- Action：產生／修改程式 → 執行 → 新分數
- 工具例：GitHub Copilot、Cursor、Gemini CLI

### 互動型態演進
- 回合制：goal / obs / action 清楚分段
- 即時互動：語音對話中可隨時插話改方向（說到一半叫停換故事）

---

## 三大關鍵能力

### 1. 根據經驗調整行為
- 寫出爛程式 → 看到錯誤回饋 → 下一版修正
- 問題：經驗太多時，若每次回顧「整段人生」會有害（類比超憶症 HSAM）
- 解法：只檢索**相關**經驗 → 本質是 **RAG／Memory**
- StreamBench：評測模型能否隨序列問題從錯誤中改進
- ChatGPT Memory：Write 模組決定記什麼；Read 模組回答時取用

### 2. AI 如何使用工具
常用工具：
- Python
- Search Engine（RAG）
- Other AI（不同能力、可能更貴）

觀念：
- 工具像 Function：知道怎麼用即可（Function Call）
- 通用流程示意：
  1. System prompt 告訴模型：工具用法、可用工具清單
  2. 模型輸出 `<tool>...</tool>`（只是文字，不會自己真執行）
  3. **Agent 開發者**實際呼叫函式
  4. 把結果包成 `<output>...</output>` 塞回
  5. 模型再接龍，產出使用者看得到的答案

重要警告：
- **不要過度相信工具**
- 例：Google AI Overview 整理到「披薩起司用膠水黏」的玩笑文
- 工具回傳 100°C／10000°C：模型未必總能判斷異常
- 即使檢索內容都對，模型仍可能張冠李戴（兩個同名「李宏毅」混成一人）

### 3. AI 能不能做計劃
- Reactive：看一眼就 action
- Planning：先產出 plan（action1→2→3），再執行
- 參考：Plan-and-Solve Prompting
- **計畫就是要拿來改的**：對手出招不同、跳出廣告視窗 → 依新 observation 產生 plan'
- TravelPlanner benchmark：行程規劃常出現不合理時間／預算超標等失敗

---

## 簡報結尾總結
AI Agent 關鍵能力剖析：
1. 如何根據經驗調整行為
2. 如何使用工具
3. 能不能做計劃
