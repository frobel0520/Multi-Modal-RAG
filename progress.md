# Progress

## 現況
- **`main` 分支**：已整合 PR #27／#28 的工作階段、查詢限制與 KV 限流修正，以及 PR #29 的鐵道問答離線評測。
- **正式部署**：Owner 於 2026-11-28 決定暫時不上線。已移除 `main` 推送的自動部署觸發，保留 CI。若日後恢復上線，由 Owner 從 `main` 手動啟動 Pages 部署。
- **Harbor 納管**：保留專案追蹤。公開網址與線上探測待 Owner 決定恢復部署且完成發布後再設定。

## 進行中與下一步
- [x] **CR-001 第一階段離線驗收**（[Issue #20](https://github.com/frobel0520/Multi-Modal-RAG/issues/20)）：15 筆快照值及三張離線圖表核對通過。22 題 HTTP 評測與三種真實圖表的本機瀏覽器 OCR 通過。北捷下載內容已變更，固定快照沿用原版。[離線驗收紀錄](docs/05-cr-001-rail-statistics.md#第一階段離線驗收2026-12-01)
- T08（#6）已完成；原 ESG 語料的 T03／T04／T09（#7／#9／#8）已於 2026-11-25 由 Owner 取消。[ESG 離線計分器的合成驗證](docs/evidence/eval-report.md)保留為歷史證據，正式 ESG 評測維持未評分。

## 暫緩
- **T10**（[Issue #10](https://github.com/frobel0520/Multi-Modal-RAG/issues/10)）：Cloudflare Pages 正式部署、線上資安檢查與 p50／p95 效能驗收暫緩，等 Owner 決定恢復後再排程。既有本機測試與建置產物標頭檢查見 [Pages 離線預檢](docs/evidence/mvp-release-gate.md)。

## 擁有者事前準備（部署與真實整合前必要操作）
- 雲端帳號與金鑰（Supabase、Google OAuth Client、Gemini API Key、GitHub／Worker Secrets）：2026-11-25 Owner 決定短期不做，任務已取消；需要時再重開。

## 已知限制與待辦
- 鐵道問答無 Supabase、Workers AI 或 Gemini 執行依賴。正式登入、跨 isolate 限流、真機與正式效能留待 T10。
- 沿用 Owner 白名單；鐵道截圖由瀏覽器本機處理，API 接收可核對的圖表代碼與數值。
