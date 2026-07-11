# 課前一頁複習卡｜專業班 Part A + Part B

開課前快速掃一遍即可。

---

## Part A｜生成式人工智慧與大型語言模型

### 一句話
生成式 AI = 把基本單位（Token／Pixel／Sample）用正確順序組合成有結構的輸出。LLM 本質是**文字接龍**。

### 必記觀念
| 觀念 | 重點 |
|------|------|
| Token | 文字生成的基本單位 |
| Autoregressive | 一次接一個 token，再把結果塞回輸入 |
| 為何答案每次不同 | 依機率分佈抽樣（擲骰子） |
| 為何會唬爛 | 只找「合理的下一字」，不是查真相 |
| Classification ≠ GenAI | 分類是有限選項；生成是近乎無窮組合 |

### AI 詞彙地圖
```
人工智慧 (目標)
 └─ 生成式 AI (目標之一)
      └─ 手段：機器學習 → 深度學習 → Transformer → 語言模型
```

### 不訓練也能變強（Part 1，課上重點）
1. **叫模型思考**：Chain of Thought（`Let's think step by step`）
2. **提供資訊／範例**：RAG、In-context learning（參數沒變）
3. **拆解任務**：大綱→分段→摘要；自我檢查
4. **使用工具**：搜尋、寫程式、Function Call
5. **多模型合作**：討論、角色分工（PM／工程師／使用者）

> 課上 Part 1：**沒有任何模型被訓練**。把 LLM 當「在線新人助理」——有常識，但不懂你的私事。

### 訓練三階段（Part 2）
| 階段 | 比喻 | 技術 | 做什麼 |
|------|------|------|--------|
| 1 | 自我學習 | Pre-train（自督導） | 海量文字學接龍 → Foundation Model |
| 2 | 名師指點 | Instruction Fine-tuning | 人類示範怎麼當助理 |
| 3 | 實戰打磨 | RLHF | 用人類偏好調整輸出 |

關鍵：用 Pre-train 參數當初始化，再微調；否則少量標註資料容易過擬合（overfitting）。

---

## Part B｜AI Agent（專業班）

### 一句話
一般用法：給**明確指令**，一個口令一個動作。  
Agent：給**目標**，AI 自己多步驟、邊觀察邊調整。

### 核心迴圈（貫穿整堂）
```
Goal（目標）
  ↓
Observation（現況／背景）
  ↓
Action（行動）──互動環境──→ 新 Observation
  ↓
重複直到目標達成
```

本質仍是 LLM 文字接龍：把 Goal + Observation 當輸入，接出下一個 Action。

### 例子速記
- 圍棋：Goal=贏棋，Obs=盤面，Action=落子
- 虛擬村莊：每個 NPC 都是一顆 LLM
- Computer Use：Obs=螢幕畫面，Action=滑鼠／鍵盤
- 寫 code Agent：Goal=達標分，Obs=程式／成績，Action=改 code

### 三大關鍵能力
1. **依經驗調整行為**  
   - 看錯→修正→變好  
   - 經驗太多要用 **RAG／記憶** 只取相關片段（別整本人生回憶）
2. **使用工具**  
   - 工具 = Function（知道怎麼用，不必懂內部）  
   - Function Call：模型輸出呼叫指令 → 開發者真的執行 → 結果塞回再接龍  
   - **不要盲目相信工具輸出**（膠水披薩、氣溫 10000°C）
3. **做計畫**  
   - 先 Plan 再 Action  
   - 計畫趕不上變化 → 依新 Observation 產生 Plan'

### 課上重要聲明
- Part B **沒有任何模型被訓練／fine-tune**，只用現成 LLM 做 inference  
- 「AI Agent」各家定義不同，本課定義以上述 Goal–Action–Observation 為準

---

## 課前 checklist
- [ ] Gemini API Key 申請完成
- [ ] Part A 重點讀過
- [ ] Part B 重點讀過
- [ ] （選）Colab／Python 基礎影片
- [ ] 報到時間、學新館路線確認
