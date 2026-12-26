# 資料私隱與知識產權保護 Data Privacy & IP Protection

個人資料私隱、第三方供應商風險與知識產權保護檢查：收集最小化、用途同意、保存刪除、供應商與開源授權核實、秘密管理。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手喺程式、相簿檔案庫、機構網站公開發布前做把關——資料盤點、用途同意、保存刪除、供應商核實、IP 授權同出事應對。

## 適用場景
- 新程式／網站上線前私隱同授權檢查。
- 接第三方服務、追蹤或雲端上傳前核實條款同資料去向。
- 開源發布前掃描秘密、私人資料同第三方素材授權。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/data_privacy_ip_protection/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「呢個網站公開前，幫我查收乜資料、存邊度、留幾耐、點刪。」
- 「接呢個免費第三方工具之前，核實佢收乜資料同條款陷阱。」
- "Audit this app's data collection, retention and third-party licences before release."

## 限制
- 只俾一般資訊同檢查框架，**唔係法律意見**；正式公開、登記、簽約前查官方來源，重要決定建議專業覆核。
- 私人資料、密碼、Key、驗證碼唔入聊天、技能或報告；憑證經安全流程。
- 預設本機處理、唔加第三方追蹤；兒童／SEN／長者／健康類從嚴。
- 對外接觸、公開發布、開帳戶、付款逐次經用戶批准；唔教繞過地區限制。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 elevha/elevha-skills data-and-ip-protection（MIT，Copyright ELEVHA Consulting）三柱概念，內容按香港情境自行撰寫，唔複製原文。

---

## English

Personal-data privacy, third-party vendor risk and intellectual-property checks: data minimisation, purpose and consent, retention and deletion, vendor and open-source licence verification, and secret management.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory (e.g. `custom-skills/data_privacy_ip_protection/`), then reload. No extra API key required. Directory locations vary by platform; follow your platform's documentation.

**Use:** "Before this site goes public, check what data it collects, where it lives, how long it is kept and how it is deleted." / "Verify this free third-party tool's data practices and terms before we integrate it." / "Audit this app's data collection, retention and licences before release."

**Limits:** general information and a checking framework only — **not legal advice**; verify official sources before publishing, registering or signing, and seek professional review for important decisions. Never put private data, passwords, keys or verification codes in chat, skills or reports; credentials go through secure flows. Local-first by default, no third-party tracking; stricter rules for children/SEN/elderly/health data. External contact, publication, account creation and payment need per-item user approval; never teach bypassing regional restrictions.

**Licence:** MIT, see [LICENSE](LICENSE). Original local work borrowing only the three-pillar concept from elevha/elevha-skills data-and-ip-protection (MIT, Copyright ELEVHA Consulting), written for the Hong Kong context from scratch, no original text copied.
