# 📧 Gmail AI 智能助理系統架構規劃

## 🎯 系統目標

建立一個智能 Gmail 管理系統，透過 AI 自動化處理郵件：
- **自動摘要**：使用 DeepSeek AI 整理郵件內容
- **智能清理**：自動識別並處理垃圾郵件、過期郵件
- **多平台輸出**：支援語音、Telegram Bot、Apple TV、Home Dashboard
- **向量索引**：使用 Chroma/Qdrant 建立語義搜尋能力

---

## 🏗️ 系統架構

```
┌─────────────────────────────────────────────────────────────┐
│                      輸入層 (Input Layer)                      │
├─────────────────────────────────────────────────────────────┤
│  Gmail API  │  Google Photos API  │  檔案附件處理              │
│  - 郵件提取  │  - 相簿照片提取      │  - PDF/Word/圖片解析      │
│  - 附件下載  │  - 元數據提取        │  - OCR 文字識別            │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   資料處理層 (Processing Layer)                │
├─────────────────────────────────────────────────────────────┤
│  文本提取    │  元數據提取  │  向量化 (Embedding)              │
│  - 郵件正文  │  - 日期時間  │  - 使用 OpenAI/本地模型          │
│  - 附件內容  │  - 發件人    │  - 照片描述向量化                │
│  - 照片描述  │  - 標籤分類  │  - 語義搜尋索引                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   向量資料庫層 (Vector DB Layer)               │
├─────────────────────────────────────────────────────────────┤
│  Chroma / Qdrant                                             │
│  - 郵件向量索引 (郵件 ID, 內容, 元數據)                        │
│  - 照片向量索引 (照片 ID, 描述, 元數據)                        │
│  - 語義搜尋 (相似郵件、相關照片)                               │
│  - 時間序列索引 (按日期查詢)                                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    AI 處理層 (AI Layer)                        │
├─────────────────────────────────────────────────────────────┤
│  DeepSeek-R1 / V2 (本地或自架)                                │
│  - 郵件摘要生成                                                │
│  - 郵件分類和標籤                                              │
│  - 垃圾郵件識別                                                │
│  - 自動回覆建議                                                │
│  - 清理建議 (哪些郵件可刪除)                                   │
│  - 語義查詢處理                                                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   輸出層 (Output Layer)                        │
├─────────────────────────────────────────────────────────────┤
│  Telegram Bot  │  語音合成  │  Apple TV  │  Home Dashboard    │
│  - 郵件通知    │  - TTS     │  - 播放摘要 │  - Web UI           │
│  - 摘要查詢    │  - 語音播報 │  - 視覺化  │  - 統計圖表          │
│  - 互動操作    │  - 多語言  │  - 控制    │  - 搜尋介面          │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 專案結構規劃

```
gmail-ai-assistant/
├── README.md                          # 專案說明
├── ARCHITECTURE_PLAN.md               # 本文件
├── pyproject.toml                     # Poetry 依賴管理
├── .env.example                       # 環境變數範例
├── .gitignore                         # Git 忽略文件
│
├── config/                            # 配置模組
│   ├── __init__.py
│   ├── settings.py                    # 配置管理 (1Password 整合)
│   └── constants.py                   # 常數定義
│
├── services/                          # 核心服務
│   ├── __init__.py
│   ├── gmail_service.py              # Gmail API 服務
│   │   - fetch_emails()              # 提取郵件
│   │   - download_attachments()      # 下載附件
│   │   - extract_email_content()     # 提取郵件內容
│   │   - get_email_metadata()        # 提取元數據
│   │
│   ├── photo_service.py              # Google Photos 服務
│   │   - fetch_photos()              # 提取照片
│   │   - extract_photo_metadata()   # 照片元數據
│   │   - get_photo_descriptions()    # 照片描述（如已有 Photoprism）
│   │
│   ├── document_processor.py         # 文件處理服務
│   │   - extract_pdf_text()          # PDF 文字提取
│   │   - extract_word_text()         # Word 文字提取
│   │   - ocr_image()                 # 圖片 OCR
│   │   - extract_metadata()          # 文件元數據
│   │
│   ├── embedding_service.py          # 向量化服務
│   │   - generate_email_embedding()  # 郵件向量化
│   │   - generate_photo_embedding()   # 照片向量化
│   │   - batch_embed()                # 批量向量化
│   │
│   ├── vector_db_service.py          # 向量資料庫服務
│   │   - init_vector_db()            # 初始化 (Chroma/Qdrant)
│   │   - store_email()               # 儲存郵件向量
│   │   - store_photo()               # 儲存照片向量
│   │   - semantic_search()           # 語義搜尋
│   │   - query_by_date()             # 按日期查詢
│   │   - query_similar()             # 相似內容查詢
│   │
│   ├── deepseek_service.py           # DeepSeek AI 服務
│   │   - generate_summary()          # 生成郵件摘要
│   │   - classify_email()            # 郵件分類
│   │   - detect_spam()               # 垃圾郵件檢測
│   │   - suggest_cleanup()           # 清理建議
│   │   - answer_query()              # 回答查詢
│   │   - chat()                      # 對話介面
│   │
│   ├── summary_service.py            # 摘要服務
│   │   - summarize_email()           # 單封郵件摘要
│   │   - summarize_batch()           # 批量郵件摘要
│   │   - generate_daily_summary()    # 每日摘要
│   │   - generate_weekly_summary()   # 每週摘要
│   │
│   └── cleanup_service.py            # 清理服務
│       - analyze_email_importance()  # 分析郵件重要性
│       - suggest_deletion()           # 建議刪除
│       - auto_archive()               # 自動歸檔
│       - auto_delete()                # 自動刪除（可配置）
│
├── output/                            # 輸出介面
│   ├── __init__.py
│   ├── telegram_bot.py               # Telegram Bot
│   │   - send_summary()              # 發送摘要
│   │   - handle_query()              # 處理查詢
│   │   - interactive_menu()          # 互動選單
│   │
│   ├── tts_service.py                # 文字轉語音
│   │   - generate_speech()           # 生成語音
│   │   - play_audio()                # 播放音訊
│   │   - multi_language_tts()         # 多語言 TTS
│   │
│   ├── apple_tv_service.py           # Apple TV 整合
│   │   - display_summary()           # 顯示摘要
│   │   - play_summary_audio()         # 播放摘要音訊
│   │   - control_playback()          # 播放控制
│   │
│   └── dashboard_service.py          # Home Dashboard
│       - generate_web_ui()           # 生成 Web UI
│       - create_statistics()         # 統計資料
│       - search_interface()          # 搜尋介面
│
├── utils/                             # 工具函數
│   ├── __init__.py
│   ├── logger.py                     # 日誌配置
│   ├── cache_helper.py               # 緩存輔助（Redis）
│   ├── op_loader.py                  # 1Password 整合
│   └── text_processor.py             # 文字處理工具
│
├── workers/                           # 背景任務
│   ├── __init__.py
│   ├── email_sync_worker.py          # 郵件同步背景任務
│   ├── photo_sync_worker.py          # 照片同步背景任務
│   ├── summary_worker.py             # 摘要生成背景任務
│   └── cleanup_worker.py             # 清理背景任務
│
├── api/                               # API 服務（可選）
│   ├── __init__.py
│   ├── main.py                       # FastAPI 主程式
│   └── routes/
│       ├── email_routes.py           # 郵件 API
│       ├── search_routes.py          # 搜尋 API
│       └── summary_routes.py         # 摘要 API
│
├── cli.py                             # CLI 工具
│   - sync_emails                      # 同步郵件
│   - generate_summary                 # 生成摘要
│   - cleanup_emails                   # 清理郵件
│   - query                            # 查詢郵件
│
└── tests/                             # 測試
    ├── test_gmail_service.py
    ├── test_vector_db.py
    ├── test_deepseek_service.py
    └── test_summary_service.py
```

---

## 🔧 技術棧規劃

### 核心技術

1. **Gmail API**
   - `google-api-python-client` - Gmail API 客戶端
   - `google-auth` - Google 認證
   - OAuth 2.0 授權流程

2. **Google Photos API**
   - `google-photos-library` - Photos API 客戶端
   - 或使用現有的 Photoprism 系統整合

3. **文件處理**
   - `PyPDF2` / `pdfplumber` - PDF 處理
   - `python-docx` - Word 文件處理
   - `Pillow` + `pytesseract` - OCR 圖片文字識別
   - `python-magic` - 檔案類型檢測

4. **向量化與搜尋**
   - `chromadb` - Chroma 向量資料庫
   - `qdrant-client` - Qdrant 向量資料庫（可選）
   - `sentence-transformers` - 本地 embedding 模型
   - 或 `openai` / `anthropic` - 雲端 embedding API

5. **AI 服務**
   - DeepSeek API 客戶端（官方或自架）
   - `openai` - 作為備用（如果 DeepSeek 不可用）
   - 本地模型支援（如 `llama.cpp` / `transformers`）

6. **輸出介面**
   - `python-telegram-bot` - Telegram Bot
   - `pyttsx3` / `gTTS` / `edge-tts` - TTS 語音合成
   - `pyatv` - Apple TV 控制
   - `fastapi` + `jinja2` - Web Dashboard

7. **資料庫與緩存**
   - `redis` - 緩存（郵件狀態、摘要結果）
   - `sqlite` / `postgresql` - 元數據儲存（可選）

8. **任務排程**
   - `celery` + `redis` - 背景任務（可選）
   - 或 `schedule` - 簡單排程

---

## 🔄 核心流程設計

### 1. 郵件同步流程

```
每日自動同步（或手動觸發）
    ↓
Gmail API 查詢新郵件（或增量同步）
    ↓
提取郵件內容（正文、附件）
    ↓
提取元數據（日期、發件人、標籤等）
    ↓
下載附件（PDF、Word、圖片等）
    ↓
處理附件（文字提取、OCR）
    ↓
生成向量 Embedding
    ↓
儲存到向量資料庫（Chroma/Qdrant）
    ↓
觸發摘要生成任務
```

### 2. 摘要生成流程

```
接收新郵件通知
    ↓
查詢向量資料庫獲取郵件內容
    ↓
調用 DeepSeek API 生成摘要
    ↓
儲存摘要結果（緩存 + 資料庫）
    ↓
根據重要性分類郵件
    ↓
發送通知（Telegram / 語音 / Dashboard）
```

### 3. 自動清理流程

```
定期掃描（每週/每月）
    ↓
調用 DeepSeek 分析郵件重要性
    ↓
識別候選刪除郵件：
  - 垃圾郵件
  - 過期通知（> 90 天）
  - 不重要廣告
  - 已處理的郵件
    ↓
生成清理建議報告
    ↓
等待用戶確認（或自動執行）
    ↓
執行清理（標記/歸檔/刪除）
    ↓
更新向量資料庫索引
```

### 4. 查詢流程

```
用戶查詢（語音/文字/Telegram）
    ↓
解析查詢意圖
    ↓
生成查詢向量 Embedding
    ↓
向量資料庫語義搜尋
    ↓
調用 DeepSeek 整合搜尋結果
    ↓
生成回答摘要
    ↓
多平台輸出（語音/Telegram/Dashboard）
```

---

## 🔐 安全與配置

### 認證機制

1. **Gmail API**
   - OAuth 2.0 授權
   - Refresh Token 自動更新
   - 1Password 儲存憑證

2. **API Keys**
   - DeepSeek API Key（1Password）
   - Vector DB 認證（1Password）
   - Telegram Bot Token（1Password）

### 配置管理

- 使用 1Password CLI 整合（參考現有專案）
- 環境變數範例：
  ```
  GMAIL_CLIENT_ID=op://private/gmail/client_id
  GMAIL_CLIENT_SECRET=op://private/gmail/client_secret
  DEEPSEEK_API_KEY=op://private/deepseek/api_key
  VECTOR_DB_URL=op://private/vectordb/url
  TELEGRAM_BOT_TOKEN=op://private/telegram/bot_token
  ```

---

## 📊 資料結構設計

### 郵件向量資料結構

```python
{
    "id": "gmail_message_id",
    "email_id": "unique_email_id",
    "content": "郵件完整內容",
    "embedding": [0.1, 0.2, ...],  # 向量
    "metadata": {
        "subject": "郵件主題",
        "from": "發件人",
        "to": "收件人",
        "date": "2025-01-01T00:00:00Z",
        "labels": ["INBOX", "IMPORTANT"],
        "attachment_count": 2,
        "importance_score": 0.8
    },
    "summary": "AI 生成的摘要",
    "created_at": "2025-01-01T00:00:00Z"
}
```

### 照片向量資料結構

```python
{
    "id": "photo_id",
    "photo_url": "https://...",
    "description": "照片描述（從 Photoprism 或 AI 生成）",
    "embedding": [0.1, 0.2, ...],
    "metadata": {
        "filename": "IMG_001.jpg",
        "date_taken": "2025-01-01T00:00:00Z",
        "location": "Taipei, Taiwan",
        "tags": ["vacation", "family"],
        "size": 1024000,
        "width": 1920,
        "height": 1080
    },
    "created_at": "2025-01-01T00:00:00Z"
}
```

---

## 🚀 實施階段規劃

### 階段 1：基礎架構（1-2 週）
- [ ] 專案初始化（Poetry、依賴管理）
- [ ] Gmail API 整合（郵件提取、附件下載）
- [ ] 基礎文件處理（PDF、Word、圖片 OCR）
- [ ] 向量資料庫設定（Chroma/Qdrant）
- [ ] 基礎向量化服務

### 階段 2：AI 整合（1-2 週）
- [ ] DeepSeek API 整合
- [ ] 郵件摘要生成
- [ ] 郵件分類和標籤
- [ ] 垃圾郵件檢測
- [ ] 語義搜尋功能

### 階段 3：自動化功能（1 週）
- [ ] 郵件同步背景任務
- [ ] 自動摘要生成
- [ ] 清理建議系統
- [ ] 自動歸檔/刪除功能

### 階段 4：輸出介面（1-2 週）
- [ ] Telegram Bot 整合
- [ ] TTS 語音合成
- [ ] Apple TV 整合
- [ ] Web Dashboard

### 階段 5：優化與測試（1 週）
- [ ] 性能優化
- [ ] 緩存機制
- [ ] 錯誤處理
- [ ] 測試覆蓋

---

## 💡 技術考量

### DeepSeek 整合選項

1. **DeepSeek API（雲端）**
   - 使用官方 API
   - 簡單快速，但需要網路連線

2. **DeepSeek 本地部署**
   - 使用 `ollama` 或 `vllm` 部署
   - 需要 GPU 資源
   - 完全私有化

3. **混合模式**
   - 簡單查詢用本地模型
   - 複雜任務用 API

### 向量資料庫選擇

1. **Chroma**
   - 輕量級，易於部署
   - 適合中小型資料量
   - 本地部署簡單

2. **Qdrant**
   - 高性能，適合大量資料
   - 支援分散式部署
   - 需要更多資源

### Photoprism 整合

如果已有 Photoprism 系統：
- 直接讀取 Photoprism 的 embedding 資料
- 或透過 API 整合照片描述
- 避免重複處理照片

---

## 📝 下一步行動

1. **確認需求**
   - 確認 DeepSeek 部署方式（API vs 本地）
   - 確認向量資料庫選擇（Chroma vs Qdrant）
   - 確認 Photoprism 整合方式

2. **環境準備**
   - Gmail API 憑證申請
   - DeepSeek API Key 取得
   - 向量資料庫環境設定

3. **開始開發**
   - 從階段 1 開始實施
   - 逐步建立各模組

---

**建立日期**: 2025-01-XX  
**最後更新**: 2025-01-XX

