# 🌐 HELIX Documentation - 多語言新增與貢獻指南

歡迎加入 HELIX 社群！本專案採用 **mkdocs-static-i18n** 插件的後綴（suffix）方案來實現多語言支援。
為了讓未來的貢獻者能以最快、最簡單的方式新增其他語言（如簡體中文、日語、西班牙語等），我們設計了「**全域翻譯字典**」架構。

你**完全不需要碰觸複雜的 HTML DOM 結構或編寫 JS 渲染邏輯**。只需按照以下 **3 個步驟**，即可為全站新增一種全新語言！

---

## 🚀 快速新增語言 3 步驟

### 步驟 1：在 `mkdocs.yml` 中新增語系配置
打開根目錄下的 `mkdocs.yml`，找到 `plugins` 區段底下的 `i18n` 設定，在 `languages` 列表中新增你要擴充的語系。

**例如，若要新增「日語 (ja)」：**
```yaml
        - locale: ja
          name: 日本語
          build: true
          nav_translations:
            About: 關於的日文譯名
            Start Here: 從這裡開始的日文譯名
            Concepts: 核心概念的日文譯名
            # 在此翻譯側邊欄對應的英文標題...
```

---

### 步驟 2：在全域翻譯字典中加入 UI 文字
我們的自訂模板和腳本已經高度解耦，所有的 UI 靜態文字都儲存在「翻譯字典」中。你只需要在以下三個位置，為你的語言代碼（Locale Key，如 `ja`）新增對應的字串資源：

#### ① 頂部導覽列與主按鈕文字
打開檔案：[_overrides/partials/header.html](file:///g:/code/Program/web/helix-documentation/_overrides/partials/header.html)  
在頂部的 `translation_dict` 字典中新增你的語系 Key：
```html
{% set translation_dict = {
  "en": { ... },
  "zh-TW": { ... },
  "ja": {
    "notice_alpha": "你的日文頂部公告內容...",
    "btn_join_alpha": "你的日文按鈕文字..."
  }
} %}
```

#### ② 頁面反饋按鈕文字
打開檔案：[_overrides/partials/actions.html](file:///g:/code/Program/web/helix-documentation/_overrides/partials/actions.html)  
在頂部的 `translation_dict` 字典中新增你的語系 Key：
```html
{% set translation_dict = {
  "en": { ... },
  "zh-TW": { ... },
  "ja": {
    "btn_feedback": "你的日文反饋按鈕懸停提示文字..."
  }
} %}
```

#### ③ 首次訪問彈窗提示文字 (JS)
打開檔案：[docs/_extra/javascript/extra.js](file:///g:/code/Program/web/helix-documentation/docs/_extra/javascript/extra.js)  
在彈窗函數內部的 `translations` 對照表中新增你的語系 Key：
```javascript
    const translations = {
      "en": { ... },
      "zh-TW": { ... },
      "ja": {
        wip: "你的日文彈窗警告訊息...",
        close: "你的日文關閉按鈕文字..."
      }
    };
```

---

### 步驟 3：建立對應語系的翻譯 Markdown 文件
使用 `文件名.<locale>.md` 的後綴命名慣例，在與英文原文相同的目錄下創建翻譯檔案。

**例如，若要翻譯 `install.md` 為日語：**
1. 在 `docs/getting_started/` 目錄下創建一個新檔案：`install.ja.md`
2. 將 `install.md` 的內容完整複製過去，並將所有英文內容翻譯為日語。
3. 確保 frontmatter（如 `title`）也已對應翻譯。

> 💡 **退回機制（Fallback）說明**：
> 如果你只翻譯了部分頁面，其餘未翻譯的頁面會**自動且安全地回退顯示英文原文**，不會導致網站編譯失敗，且頂部的語言切換選單依然可以正常運作。

---

## 🔍 本地測試

在提交 Pull Request 前，請先在本地進行測試，確保沒有編譯錯誤：

1. 安裝多語言套件：
   ```bash
   pip install -r requirements.txt
   ```
2. 啟動 MkDocs 本地服務：
   ```bash
   mkdocs serve
   ```
3. 打開瀏覽器訪問 `http://127.0.0.1:8000/`，在右上角切換至新語系，確認 UI 文字、側邊欄導覽翻譯以及翻譯後的文件顯示均完美符合預期！
