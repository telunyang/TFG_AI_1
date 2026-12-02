# 微型課程｜課程大綱

本課程從 Python 程式設計與資料處理出發，依序學習監督式學習、分類模型、對話式 AI 與檢索增強、多模態生成式 AI，最後透過 Vibe Coding 完成一般 AI 應用或 AI Agent 專題。教材以高中生實際操作為主，搭配 Jupyter Notebook、Python 程式、提示詞及 Flask 網站開發。

## 01｜Python 數據處理與程式複習

以園遊會活動的模擬資料為案例，複習 Python 基礎語法，練習資料運算、整理與視覺化。

- **第一節｜Python 程式基礎**：變數與資料型態、串列（list）、字典（dict）、條件判斷、迴圈及函式。
- **第二節｜NumPy 陣列運算**：一維與二維陣列、索引與切片、向量化運算、條件篩選及基本統計。
- **第三節｜Pandas 與資料視覺化**：讀取 `activity.csv`、資料選取、缺失值處理、分組彙整，以及使用 Matplotlib 製作長條圖、直方圖與圓餅圖。

**教材**：`01_Python_數據處理與程式複習.ipynb`、同名 `.html`、`activity.csv`。

## 02｜監督式學習實作

以 `Taipei_house.csv` 的臺北市房價資料為案例，學習建立與評估數值預測模型。

- **第一節｜資料與監督式學習**：特徵（X）與標籤（y）、資料探索、散佈圖，以及訓練集與測試集切分。
- **第二節｜線性迴歸模型**：使用 `LinearRegression` 訓練及預測，理解斜率、截距與殘差。
- **第三節｜模型評估與改善**：使用 MAE、R² 評估預測表現，比較不同特徵組合的結果。

**教材**：`02_監督式學習實作.ipynb`、同名 `.html`、`Taipei_house.csv`。

## 03｜分類模型與評估

以 `iris_classification.csv` 的鳶尾花資料為案例，認識分類模型與不同評估指標。

- **第一節｜分類概念與資料探索**：類別標籤、分類特徵、資料分布與訓練／測試資料切分。
- **第二節｜邏輯斯迴歸分類**：使用 `LogisticRegression` 訓練與預測，查看分類機率、準確率及混淆矩陣。
- **第三節｜決策樹與模型比較**：使用 `DecisionTree`、調整樹深度，認識欠擬合、過度擬合、Precision 與 Recall。

**教材**：`03_分類模型與評估.ipynb`、同名 `.html`、`iris_classification.csv`。

## 04｜對話 AI 與檢索增強實作

選擇 `gemini/` 或 `ollama/` 其中一組教材，利用 AI 輔助開發，將單輪對話程式改造成支援多輪記憶、Excel 知識庫與即時網路檢索的 Flask 網站。

- **第一階段｜Flask 多輪對話網站**：將 `Flask_專案產生Prompt.md` 與對應的 `gemini_single_turn.py` 或 `ollama_single_turn.py` 一起上傳至 AI 平台，產生具備串流回覆與 `history.json` 對話記憶的 Flask 專案。下載、解壓縮並執行網站，體驗多輪對話。
- **第二階段｜檢索增強生成（RAG）**：回到同一個 AI 對話，上傳 `Excel_BM25_檢索增強Prompt.md`，在既有網站加入 Excel + BM25 + jieba 關鍵字檢索，以及 DDGS 網路搜尋、網頁正文擷取、相關性排序、來源顯示與快取。自行蒐集的 `.xlsx` 為選用附件；沒有 Excel 也能使用網路檢索。
- **執行與測試**：在 Windows CMD 安裝生成專案的套件（`pip install -r requirements.txt`），設定 Gemini API Key 或 Ollama 連線，執行 `python app.py`，測試一般聊天、延續前文的問題、Excel 檢索與網路檢索。更新專案時可複製舊版 `history.json`，保留原有對話。

| 教材 | 內容 |
| --- | --- |
| `04/gemini/` | Google GenAI 單輪對話程式、兩份開發 Prompt、`requirements.txt`、`.env.example`、`check_models.py` |
| `04/ollama/` | 本機或遠端 Ollama 單輪對話程式、兩份開發 Prompt、`requirements.txt` |
| `04/流程.txt` | 兩階段實作操作順序 |

> Ollama 版檢索增強 Prompt 另包含多輪查詢意圖解析、查詢改寫，以及回答正文與來源區塊分離等規範。本單元提供的是產生與擴充網站的教材，不是已完成的 Flask 專案。真正的 API Key 應保留於本機 `.env`，不要上傳至 AI 平台。

## 05｜多模態生成式 AI 實作

使用 Colab 或 Kaggle 的 Jupyter Notebook 操作圖片、影片與音樂生成模型，練習安裝環境、下載模型、設定 Prompt 與生成參數、預覽及下載成果。

| 類型 | 模型 | 實作內容 | 教材環境 |
| --- | --- | --- | --- |
| 圖片 | Z-Image-Turbo | 文字生成圖片（T2I） | Colab、Kaggle |
| 圖片 | Qwen Image 2.1 | 文字生成圖片、單張圖片編輯、多張參考圖片生成 | Kaggle |
| 影片 | LTX-2.5 | T2V、I2V、FLF2V | Kaggle |
| 影片 | MiniMax H3 | T2V、I2V、L2VA、FLF2V、R2V | Kaggle |
| 影片 | HyperFlow H3 Flash | T2V、I2V、L2VA、FLF2V、R2V | Kaggle |
| 音樂 | HeartMuLa | 曲風與歌詞設定、音樂生成 | Kaggle |
| 音樂 | YuE2 | Style Prompt、歌詞與 Section Tags、音樂及樂譜成果 | Colab、Kaggle |

**影片生成模式**：T2V（文字生成影片）、I2V（起始圖片生成影片）、L2VA（最後影格生成影片）、FLF2V（指定首尾影格生成影片）、R2V（參考素材生成影片）。各影片 Notebook 另提供擷取最後影格的選用步驟。

### 教材與 API 串接

- `05/colab/`：Z-Image-Turbo、YuE2，共 2 組教材；YuE2 提供從 Google Drive 下載預編譯引擎的步驟。
- `05/kaggle/`：全部 7 種模型，共 7 組教材。
- 每組教材均包含 `.ipynb` 與對應的 `_client.py`，Notebook 提供選用的 ngrok 與 FIFO 遠端 API，供第 06 單元的 Flask 專題串接使用。
- `05/colab/06_YuE2_音樂生成/YuE2_Reference_Prompt.md`：提供給 LLM 的音樂提示詞參考指南，依文字、故事、歌詞或創作需求產生 `style` 與 `lyrics`（含 Section Tags），以 JSON 格式輸出，供程式直接使用。

> 共 7 種模型、9 組 Notebook 與 Python Client 教材。子資料夾及檔名沿用 `06_` 前綴，但歸類於第 05 單元。請依 Notebook 要求選擇 GPU 與執行環境；實際生成能力及效能依模型、參數與硬體而異。

## 06｜AI 應用與 AI Agent 專題開發

以自然語言描述專題需求，透過 Vibe Coding 完成可操作的 Flask 網站。依專題的複雜程度及使用方式，選擇以下三種教材之一。

| 教材路徑 | 開發方式 | 適用情境 |
| --- | --- | --- |
| `06/free/general/` | 一階段：一般 Python 流程與模型 API | 一般 AI 應用、資料檢索、多模態生成，不使用 Agent 框架 |
| `06/free/ai_agents/` | 一階段：AG2 多 Agent 協作 | 需要 Agent 分工、工具呼叫、條件交接與品質審查的專題 |
| `06/paid/` | 兩階段：先規劃及確認流程，再開發 | 希望先以視覺化工具檢查、修改 Agent 協作流程的專題 |

### A｜直接開發 Flask 專題（`free/general/`、`free/ai_agents/`）

1. 選擇一般 AI 應用或 AI Agent 版本，填寫對應的 `01_專案需求表.docx`。
2. 將填好的 Word 與同資料夾的 `02_直接開發Flask專案.md` 一起上傳至 AI 平台；需要時再附 Excel 知識庫及使用模型的 `.ipynb`、`_client.py`。
3. 由 AI 直接規劃、實作及測試，下載完整 Flask 專案 ZIP，依生成專案的 README 設定並執行網站。不需先產生 JSON 或流程圖。

一般 AI 應用版由 Python 函式控制流程、條件分支與模型 API 呼叫；AI Agent 版則要求使用 AG2（教材指定 v1.3.3）實作真正的多 Agent orchestration、Function Tools 與可驗證的 Agent 交接。

### B｜先規劃流程，再開發 Flask 專題（`paid/`）

1. **規劃**：填寫 `01_專案需求表.docx`，與 `02_AI流程規劃與修改.md` 一起上傳，產生 `AI_Agent_流程設計.json`；使用多模態服務時另附對應的 `.ipynb` 與 `_client.py`。
2. **預覽與修改**：在本機瀏覽器開啟 `03_AI工作流程預覽.html`，匯入 JSON、查看 Agent 與連線、調整版面。需要修改流程邏輯時，將最新 JSON 與第 02 份 Prompt 再交給 AI 更新。
3. **開發**：確認最終 JSON 後，連同 `04_Flask專案開發.md` 及所需資料、模型附件上傳，由 AI 建立並測試完整 Flask 專題。

### 選用功能與注意事項

- **模型服務**：依需求使用 Gemini、Ollama 或其他可用的模型 API。
- **資訊檢索**：Excel + BM25 + jieba、DDGS 網路搜尋、requests／Playwright 網頁正文擷取、獨立 Excel 快取；有經驗證的 Embedding 服務時可選用 Hybrid Retrieval（BM25 + Dense + RRF）。
- **多模態生成**：串接第 05 單元的圖片、影片與音樂生成 API；依實際需求與附件設定生成參數、風格、影片長度及成果下載。
- **執行與驗收**：依需求驗證檢索來源、生成成果、實際執行進度、錯誤處理、有限次重試及歷史紀錄。需求表只填實際需要的功能，API Key 只填環境變數名稱，不填真正的金鑰。

> `free/` 與 `paid/` 是教材既有的資料夾名稱，並不保證所使用的 AI 平台、模型或 API 免費或必須付費。流程預覽 HTML 只是規劃工具，實際 Agent 與網站功能須由開發階段實作及驗證。
