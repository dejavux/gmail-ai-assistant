# 📧 Gmail AI 智能助理

一個智能 Gmail 管理系統，透過 AI 自動化處理郵件，支援自動摘要、智能清理、語義搜尋和多平台輸出。

## ✨ 功能特色

- 🤖 **AI 驅動**：使用 DeepSeek-R1/V2 進行郵件摘要、分類和清理建議
- 📊 **向量索引**：使用 Chroma/Qdrant 建立語義搜尋能力
- 📎 **附件處理**：自動提取 PDF、Word、圖片等附件內容並進行 OCR
- 📸 **照片整合**：整合 Google Photos 和 Photoprism 照片系統
- 🎯 **自動清理**：智能識別垃圾郵件和過期郵件，自動歸檔或刪除
- 📱 **多平台輸出**：支援 Telegram Bot、語音播報、Apple TV、Web Dashboard

## 🏗️ 系統架構

```
Gmail API / Files / Photos
         ↓
Text / Metadata Extraction
         ↓
Chroma / Qdrant Vector Index
         ↓
DeepSeek-R1 or V2 (Local or Self-hosted)
         ↓
Voice / Telegram Bot / Apple TV / Home Dashboard
```

詳細架構說明請參考 [ARCHITECTURE_PLAN.md](./ARCHITECTURE_PLAN.md)

## 🚀 快速開始

### 前置需求

- Python 3.9+
- Poetry（依賴管理）
- Gmail API 憑證
- DeepSeek API Key（或本地部署）
- 向量資料庫（Chroma 或 Qdrant）

### 安裝

```bash
# 克隆專案
git clone https://github.com/yourusername/gmail-ai-assistant.git
cd gmail-ai-assistant

# 安裝依賴
poetry install
```

### 設定

1. 複製環境變數範例：
```bash
cp .env.example .env
```

2. 設定 1Password 整合（參考 `ARCHITECTURE_PLAN.md`）

3. 配置 Gmail API 憑證

## 📝 使用方式

### CLI 命令

```bash
# 同步郵件
poetry run python cli.py sync-emails

# 生成摘要
poetry run python cli.py generate-summary

# 查詢郵件
poetry run python cli.py query "上週關於專案的郵件"

# 清理郵件
poetry run python cli.py cleanup-emails
```

## 🔧 技術棧

- **Gmail API**: Google API Python Client
- **向量資料庫**: Chroma / Qdrant
- **AI 服務**: DeepSeek-R1/V2
- **文件處理**: PyPDF2, python-docx, pytesseract
- **輸出介面**: Telegram Bot, TTS, Apple TV, FastAPI

## 📚 文檔

- [架構規劃](./ARCHITECTURE_PLAN.md) - 完整的系統架構和設計文檔

## 🔐 安全

- 使用 1Password CLI 管理敏感憑證
- OAuth 2.0 授權流程
- 本地向量資料庫支援（可選）

## 📄 授權

MIT License

## 🤝 貢獻

歡迎提交 Issue 和 Pull Request！

---

**狀態**: 🚧 開發中

