# 開源工具與官方資料

#1–#20 對應 [原始清單](checklist.md)，#21–#32 對應 [前端品質檢查](frontend-quality.md)。依驗收範圍選用，優先沿用專案現有測試環境。

原始 20 項的名稱與順序來自 Instagram 帳號 `@harrywang249249` 的短影片畫面。檢查方法與擴充項目由本專案整理。

## 開源專案與操作方式

| 項目 | 專案 | 建議用法與限制 |
| --- | --- | --- |
| 21、24、29、31、32 | [Front-End Checklist](https://github.com/thedaviddias/Front-End-Checklist) | 參考公開頁面 metadata、資源載入及發版品質的檢查範圍。 |
| 21–23、25、27、28、30 | [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/references/command.md) | 把表單欄位、焦點、動態偏好與長文字等介面規則轉成可在瀏覽器操作的驗收項目。 |
| 21–23、26、28、29 | [Impeccable](https://github.com/pbakaus/impeccable) | 沿用先比對設計意圖，再回到畫面和實作查可用性的做法。特別觀察響應式、主題及使用情境。 |
| 4–8、15、18、20 | [Playwright](https://github.com/microsoft/playwright) | 用[隔離的瀏覽器環境](https://playwright.dev/docs/api/class-browsercontext)重現不同選擇，以[網路事件](https://playwright.dev/docs/network)比對對外請求。後端排程與實際寄送仍需其他證據。 |
| 4、5、8 | [CookieConsent](https://github.com/orestbida/cookieconsent) | 實作同意管理時可參考[依類別控制腳本](https://cookieconsent.orestbida.com/advanced/manage-scripts.html)。另查直接匯入、外嵌框架、標籤管理器及撤回後仍在執行的追蹤。 |
| 13–15 | [axe-core](https://github.com/dequelabs/axe-core) 與 [The A11Y Project](https://www.a11yproject.com/checklist/) | 在初始頁、開啟的對話框與表單出錯時分別掃描。[Playwright 無障礙測試](https://playwright.dev/docs/accessibility-testing)可協助重現問題，再人工檢查文字意義、焦點順序與操作結果。 |

### 第 4、5、8 項如何交叉驗證

在同一版本、地區與登入狀態下，先依用途及政策列出哪些事件需要同意。從導覽前開始觀察。每條測試路徑使用乾淨的瀏覽器環境，同一路徑則保留狀態以便驗證重載。

| 路徑 | 對需要同意的用途，觀察哪些行為 |
| --- | --- |
| 首訪，先不選 | 檢查是否在做出選擇前寫入識別碼或傳送事件。 |
| 全部拒絕 → 換頁 → 重載 | 選擇是否保留，是否仍出現追蹤，必要功能是否可用。 |
| 只同意分析 → 操作頁面 | 僅觸發已選類別，檢查廣告或其他未選用途有沒有跟著啟動。 |
| 接受 → 撤回 → 操作 → 重載 | 比對撤回前後的新事件及儲存狀態。檢查是否需要重載才會停止。另查既有資料的處理承諾。 |

記下觸發步驟、儲存鍵名、目的地主機、用途、請求時間與欄位名。單靠第三方網域無法判斷用途，第一方網域也可能轉送資料。若只有瀏覽器證據，說明可見範圍。避免附上原始 Cookie 值或完整網路紀錄。

### 第 13–15 項的技術基準

- **圖片**　用 [W3C 圖片替代文字決策樹](https://www.w3.org/WAI/tutorials/images/decision-tree/)判斷圖片是否提供新資訊。連結中的圖示若已有等價的可見文字，避免重複朗讀。
- **對比**　查 [WCAG 2.2 的 1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum) 和[大字定義](https://www.w3.org/TR/WCAG22/#dfn-large-scale)。拉丁字以 18 pt 或粗體 14 pt 為界，中日韓字型按等效大小判定。商標文字、停用元件等例外要註明理由。臨界值不要四捨五入判為通過。
- **鍵盤**　參照 [2.1.1 鍵盤操作](https://www.w3.org/TR/WCAG22/#keyboard)、[2.1.2 無鍵盤陷阱](https://www.w3.org/TR/WCAG22/#no-keyboard-trap)、[2.4.7 焦點可見](https://www.w3.org/TR/WCAG22/#focus-visible)及 [2.4.11 焦點不被完全遮住](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum)。特別測試黏在頁面底部的同意視窗與浮動導覽列。

### 擴充項目的技術基準

- **#22、#23、#27**　需要判斷可讀性、觸控與輔助技術時，查 WCAG 的重排、目標尺寸及元件名稱、角色與值。可從主要導覽、展開選單和出錯表單做人工抽查。 [WCAG 2.2](https://www.w3.org/TR/WCAG22/) [W3C Easy Checks](https://www.w3.org/WAI/test-evaluate/preliminary/)
- **#29**　Core Web Vitals 的良好門檻為 LCP ≤ 2.5 秒、INP ≤ 200 毫秒、CLS ≤ 0.1，以實際載入資料的第 75 百分位評估，桌機與手機分開。實驗室報告標明量測條件，Lighthouse 的 TBT 可用於診斷互動延遲。 [Web Vitals](https://web.dev/articles/vitals)
- **#22、#23、#32**　用瀏覽器和裝置設定重現斷點、觸控與跨瀏覽器行為。需確認軟鍵盤、特定裝置或螢幕閱讀器搭配時，記錄實際測過的環境。 [Playwright 裝置模擬](https://playwright.dev/docs/emulation)

## 依服務市場查核

以下是查核起點。先確認法域、交易類型、適用對象及生效日。提出法律結論前應重新查核官方資料，記錄查核日期與條文。這 20 項只涵蓋部分風險。

### 臺灣

- **1、6–8、18、20**　[個人資料保護法](https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0050021)第 3、5、7–9、11、19、20 條，分別查權利、必要範圍、同意及告知、刪除條件、非公務機關蒐集依據及行銷拒絕。先看頁首的生效狀態，留意已公布但尚未施行的條文。
- **2、3、10、16、18**　[消費者保護法](https://law.moj.gov.tw/LawClass/LawAll.aspx?PCode=J0170001)第 18、19、19-2 條及[通訊交易解除權合理例外情事適用準則](https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=J0170012)。核對交易前揭露、解除與退款流程。數位內容尤其要查服務性質、告知、事先同意及業別規範，避免套用一律可退或一律不退的文案。
- **9–12**　公平交易委員會的[網路廣告案件處理原則](https://www.ftc.gov.tw/internet/main/doc/docDetail.aspx?docid=12231&mid=1859&uid=165)與[薦證廣告規範說明](https://law.ftc.gov.tw/law/LawContent.aspx?id=FL037059)，可用於核對促銷條件、見證及利益關係。
- **19**　智慧財產局的[網路圖庫授權說明](https://www.tipo.gov.tw/tw/copyright/774-5053.html)可協助核對利用範圍。字型請另查各自授權，採 SIL Open Font License 時再參照 [OFL 常見問題](https://openfontlicense.org/ofl-faq/)。

### 其他市場的例子

- **4、5、8｜法國**　[CNIL 追蹤技術規則](https://www.cnil.fr/fr/cookies-et-autres-traceurs/que-dit-la-loi)與[常見問題](https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies/FAQ)說明哪些存取需要事前同意、哪些用途有例外，以及如何拒絕或撤回。依實際用途判斷是否需要同意視窗。
- **9–12、18｜美國**　FTC 的[誘導設計案例](https://www.ftc.gov/news-events/news/press-releases/2022/09/ftc-report-shows-rise-sophisticated-dark-patterns-designed-trick-trap-consumers)、[評論與見證問答](https://www.ftc.gov/business-guidance/resources/consumer-reviews-testimonials-rule-questions-answers)與[廣告宣稱指引](https://www.ftc.gov/business-guidance/advertising-marketing/advertising-marketing-basics)可用於比對隱藏費用、取消障礙和行銷證據。
- **17｜美國**　[FTC 兒童線上隱私保護規則指南](https://www.ftc.gov/business-guidance/resources/childrens-online-privacy-protection-rule-six-step-compliance-plan-your-business)涵蓋面向未滿 13 歲兒童或實際知悉向其蒐集個資等情形。查適用範圍、可驗證的家長同意及例外，其他市場另查當地規定。
