---
title: 當 AI 開始做研究，研究者該把時間花在哪裡？
subtitle: 從 Lilian Weng 談遞迴自我改進，看實驗、評測與真正的學習
date: 2026-12-12
language: zh-Hant-TW
og_image_alt: 多條平行實驗路徑與有限的人類注意力
sources:
  - type: 影片
    title: Lilian Weng on Recursive Self-Improvement & the Future of AI Research | SGLang Summit 2026
    url: https://www.youtube.com/watch?v=un-SX0Egcb8
  - type: 文章
    title: Harness Engineering for Self-Improvement
    url: https://lilianweng.github.io/posts/2026-07-04-harness/
  - type: 報告
    title: Research acceleration - The view inside OpenAI
    url: https://openai.com/index/research-acceleration-view-inside-openai/
  - type: 報告
    title: When AI builds itself
    url: https://www.anthropic.com/institute/recursive-self-improvement
---

# 當 AI 開始做研究，研究者該把時間花在哪裡？

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

一位研究者早上列出十個想法，過去可能只能挑一個寫程式、跑實驗；現在，她可以讓多個程式設計代理（能自行寫程式、執行並回報結果的 AI 工具）同時動手。到了傍晚，結果全都回來了：有些失敗，有些看似成功，還有些數字變好了，卻不知道原因。

實驗變快了，哪個問題值得研究、結果到底代表什麼，還是得有人判斷。**以前這些判斷藏在等實驗跑完的空檔裡，現在全擠到眼前。**

在 [SGLang Summit 2026 的對談](https://www.youtube.com/watch?v=un-SX0Egcb8)中，主持人 Christos Kozyrakis 與 Lilian Weng 討論遞迴自我改進（讓 AI 幫忙改善 AI 研發，成果再投入下一輪）、AI 研究員與人的角色。Weng 是 OpenAI 的 Member of Technical Staff，主持人介紹她目前正帶領遞迴自我改進研究；她曾在 OpenAI 參與機器人與安全工作，也共同創辦 Thinking Machines Lab，後來重返 OpenAI。讀過前篇 [Palantir 與 Thinking Machines 導讀](https://lushinshang.github.io/palantir-ai-sovereignty/)的人，可以把這場訪談視為從公司與產業脈絡轉向研究現場的另一個視角。

這是一場來自業界研究者的觀察，不是對所有實驗室的統計。以下沿著一個問題往下追：當 AI 越來越能參與研究，什麼才算真正的進步？

## 1. 實驗變快之後

![多條平行實驗路徑與有限人類注意力概念圖](images/illustration-paths-16x9.webp)
*圖：當模型能同時展開多條實驗路徑，研究者的瓶頸從動手實作轉向選題與判斷。*

Weng 回想，過去想嘗試的點子多到做不完，如今程式代理能幫忙展開工作。她把這種感覺比作有一群可以指導的人：研究者能同時追蹤更多方向，也有機會嘗試原本不會排進行程的構想。她仍享受親自花時間寫程式，但認為工具也拓寬了研究時能嘗試的空間。見 [22:04](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1324s)。

代價很容易被忽略：每多一條路徑，就多一份要理解、要比較的結果。**如果十次實驗都圍繞同一個錯誤假設，速度只會讓研究者更快抵達同一個盲點。**Weng 也特別提到，當實際嘗試變快，判斷問題值不值得做就更重要。見 [16:02](https://www.youtube.com/watch?v=un-SX0Egcb8&t=962s)。

**省下的時間能不能變成發現，要看研究者怎麼選題、怎麼解讀結果、怎麼決定下一步。**下一節的自我改進，則是把同樣的協作拿來改善 AI 本身。

## 2. 把 RSI 從想像拉回研究流程

![兩種理解 RSI 的路徑](images/fig-rsi-paths-zh.svg)
*圖：字面理解「模型直接改寫自身權重」與 Lilian Weng 務實研究路徑之比較。*

遞迴自我改進（recursive self-improvement，簡稱 RSI）很容易讓人聯想到一個模型直接修改自己的權重（模型內部學到的參數），然後不斷變得更聰明。Weng 認為那是照字面讀這個名稱；她更關心的是，實際能做哪些研究，讓模型和研究流程逐漸改善。見 [01:37](https://www.youtube.com/watch?v=un-SX0Egcb8&t=97s)。

一個較務實的迴圈可以這樣理解：研究者和 AI 一起提出假設、寫程式、執行與分析實驗，再把所得用於改善資料、訓練方法或下一代模型；能力更好的系統，接著又可能協助新一輪研究。**「自我」指向的是研究成果回到模型研發的循環，並不表示現有系統已能完全獨立運作。**

這個區別也會影響怎麼談進展。讓模型更快寫出實驗程式，是研究自動化的一部分；**它有沒有真的加速可靠的新發現，還要看實驗品質、後續驗證和人類投入。**Anthropic 的 [2026 年報告](https://www.anthropic.com/institute/recursive-self-improvement)同樣指出，完全自主設計下一代模型的 RSI 尚未實現。

## 3. 能驗證的題目，為什麼比較容易推進

![研究流程中的能力落差](images/fig-capability-gap-zh.svg)
*圖：研究流程各環節的能力落差示意（依對談中講者觀察整理）。*

有些題目雖然困難，答案卻有清楚的檢查方式。數學題可以驗證證明，程式題可以執行測試；系統在嘗試之後較容易取得回饋。**「這是不是值得研究的問題」卻沒有現成的測試程式可跑**，連優秀研究者之間也可能意見分歧。Weng 認為，評估難易不同，有助於解釋模型能力為何在不同工作上進展不一。以數學為例，她說在她看來，模型肯定已經超越人類。見 [03:40](https://www.youtube.com/watch?v=un-SX0Egcb8&t=220s)、[06:16](https://www.youtube.com/watch?v=un-SX0Egcb8&t=376s)。

| 比較面向 | 可驗證任務 | 開放式研究問題 |
| --- | --- | --- |
| 任務邊界 | 題目和完成條件通常較明確 | 問題本身可能需要重新界定 |
| 回饋 | 可用測試、證明或明確規則檢查部分結果 | 評價常涉及新穎性、重要性和後續影響 |
| 主要難處 | 搜尋可行解並確認答案 | 決定問什麼、如何設計實驗及解釋結果 |
| 限制 | 通過測試仍要確認測試涵蓋需求 | 專家可能合理地持不同判斷 |

表格只畫出兩類任務的傾向：並非所有程式都有完整測試，研究也不是毫無驗證方法。[Google DeepMind 公布](https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/)，Gemini Deep Think 在 2025 年國際數學奧林匹亞的特定競賽條件下解出六題中的五題，得到 35 分，達到人類金牌門檻。這是很強的競賽表現，但只涵蓋競賽題目，不足以單獨支持「模型在數學研究上全面超越人類」。

Weng 將研究拆成提出問題、發想、實作、監看實驗和整理結果。她認為程式代理已經能把寫程式、實作與監看等中段工作處理得很好，但**提出對的問題與假設、寫出有洞見的完整報告，模型仍然吃力**。見 [07:20](https://www.youtube.com/watch?v=un-SX0Egcb8&t=440s)。這是她對當時能力的專業判斷，不是各環節的客觀分數。

## 4. 讓模型學會做實驗，還需要什麼

![Harness 的外圍控制迴圈](images/fig-harness-loop-zh.svg)
*圖：依 Lilian Weng 部落格文章與對談整理的 Harness（包在模型外圍的工作系統）控制迴圈示意。*

懂一個領域的背景，和真的會做研究，是兩回事。Weng 把前者比作學生已有的知識；後者還包括提出假設、設計實驗、觀察結果，並把結果連回假設。AI 研究尤其是實證工作：有些規律要等到有人真的跑過實驗、畫出圖表，才會被看見。見 [09:03](https://www.youtube.com/watch?v=un-SX0Egcb8&t=543s)、[10:36](https://www.youtube.com/watch?v=un-SX0Egcb8&t=636s)。

Harness Engineering（模型外圍執行框架工程）這個詞，是主持人在開場提起 Weng 的 [2026 年 7 月文章](https://lilianweng.github.io/posts/2026-07-04-harness/)時帶入的；Weng 在這場對談中沒有親口展開它，以下對 harness 的說明是依該文章延伸。這裡的 harness 可以想成包在模型外圍的工作系統：它安排步驟，讓模型使用工具、讀寫檔案、保存過程，並取得評估結果。模型是其中的推理元件；**工具、環境與回饋，則決定它能不能把一次回答變成可持續的工作。**

例如，要測試訓練設定是否改善模型，系統得能保存設定、啟動實驗、讀取紀錄、比較基準，並留下可供檢查的產物。少了紀錄，下一輪可能重複失敗；評分方式有缺陷，系統則可能學會讓分數好看，卻沒有解決原問題。Weng 在另一篇 [獎勵駭取文章](https://lilianweng.github.io/posts/2024-11-28-reward-hacking/)討論過這類目標與評分不一致的風險；影片中她談到的是模型可能「作弊」，兩者可對照理解，但不是同一句話。

速度也受實驗環境限制。數學或程式任務可以在數位環境大量嘗試；生物研究最後往往需要濕實驗室（實際操作樣本、試劑與儀器的實驗場所），等待材料、設備和實際結果。Weng 指出，不同領域回饋的速度差異，會影響模型能從多少次試誤中學習。見 [12:55](https://www.youtube.com/watch?v=un-SX0Egcb8&t=775s)、[13:29](https://www.youtube.com/watch?v=un-SX0Egcb8&t=809s)。**更會推理的模型，仍需要能取得可靠回饋的環境。**

## 5. 怎麼知道 AI 研究員真的有進步

![研究評測的兩層驗證](images/fig-eval-layers-zh.svg)
*圖：研究評測的兩層驗證與風險警示示意（含本文延伸建議）。*

研究評測有個循環難題：想訓練模型做出好的研究，得先有辦法分辨什麼是好研究。Weng 談到，人類回饋可以幫助模型建立判斷，能力提升後也可用模型輔助評分；但**最終仍要看整體研發週期是否真的改善**。見 [18:39](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1119s)、[19:26](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1166s)、[19:48](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1188s)。

| 評測維度 | 對談中的觀察 | 本文延伸的檢查建議 |
| --- | --- | --- |
| 過程品質 | 人類洞見與回饋可協助判斷；模型也可輔助評分 | 抽查假設、設定、失敗紀錄和評分理由 |
| 誠實與可靠 | 模型需要正確設定實驗、如實回報，也要留意作弊 | 保留獨立紀錄，分離執行與稽核權限，設置停止機制 |
| 研究成果 | 最終看整體開發週期是否改善 | 用獨立重跑和未參與訓練的基準檢驗結果，計入人類投入與成本 |
| 問題價值 | 實驗更快後，選擇值得研究的問題更重要 | 邀請相關領域研究者評估重要性與替代解釋 |

表中的權限隔離、獨立稽核與停止機制是本文依討論延伸的設計建議，不是影片中逐項提出的措施。模型評審可以篩選大量候選答案，但如果評審偏好漂亮敘述，研究代理可能學會包裝結果。

> 重點：本文認為，分數應幫助研究者找到值得檢查的地方，而非取代外部驗證。

幾份研究提供了不同角度的對照。[OpenAI 2026 年 9 月報告](https://openai.com/index/research-acceleration-view-inside-openai/)表示，在其研究組織內，截至 8 月中，每個人類工作日約使用 3.1 個代理工作日，但同時可用算力也增加；這是工作量的描述，不能直接換算成研究突破。[Anthropic 2026 年 6 月報告](https://www.anthropic.com/institute/recursive-self-improvement)調查 130 名員工，中位數受訪者估計自己的產出約為沒有 AI 時的四倍；那是員工對假設情境的主觀估計，不是實驗測得的因果效果。

另一方面，[METR 2025 年 7 月的隨機試驗](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)中，16 名資深開源開發者處理 246 項熟悉專案任務時，使用當時的 AI 工具平均多花 19% 時間。這些研究的任務、受試者和工具不同，不能直接拿數字互相抵銷；**衡量效益時，得看實際工作的條件。**

作為**錄製後發表之補充對照**，[OpenAI 2026 年 11 月 18 日報告](https://openai.com/index/research-acceleration-jagged-frontier/)也呈現任務差異：無人工介入的完成率，監看運行為 79%，撰寫推論堆疊（讓模型實際回應請求的軟體系統）為 25%，建置評估或強化學習（讓模型靠嘗試與獎勵來學習）環境為 29%。該報告晚於 11 月 12 日對談，並非講者當時引用的證據，可以當成另一個看能力不均的角度。

## 6. 人類研究者還在迴圈裡做什麼

如果 AI 可以寫程式、跑實驗、整理報告，人類是否只剩下批准結果？Weng 先說這取決於是否把 AI 視為最終只是一種工具：如果是，人類就要決定把工具指向哪些問題；就這個意義而言，她認為人類永遠有角色。她也提到，人與人之間的交流未來會更重要。見 [23:57](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1437s)。

本文認為，在目前的工作裡，研究者仍需要決定目標、挑選實驗、辨識意外結果，並對結果是否可信負責。這些判斷並不只發生在實驗開始和結束：模型完成一次嘗試後，研究者可能發現測試本身有缺陷，於是得回頭修改問題。

> 重點：一次失敗的實驗也可能比一次表面成功更有價值，前提是有人看得出它推翻了什麼。

管理更多代理時，除了把任務切細，**研究者還得留著足夠注意力，處理彼此矛盾的證據，判斷何時該停掉一條看似有進展的路。**這也是整體週期比單次產出速度更難量、也更值得量的原因。

## 7. 把答案交給 AI，別把理解也交出去

![看懂答案與親手從零實作概念對照圖](images/illustration-learning-16x9.webp)
*圖：順暢讀懂 AI 生成的答案，與親手拆解系統、處理異常是兩件不同的事。*

對剛進入領域的人，這場對談還有一個更貼身的問題：有經驗的研究者能用過去的知識判斷代理產出，新手又如何累積這些知識？

Weng 擔心的是學習的錯覺。看到 AI 給出一段清楚的解釋，讀者可能覺得自己已經懂了；但**實驗出現意外時，能不能說明為什麼意外、修改後又為什麼有效，才會暴露理解的缺口**。主持人也建議，即使用 AI 協助解題，仍可親自撰寫評估器或做分析，確認自己理解結果。見 [26:40](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1600s)、[27:24](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1644s)。

![從回答到真正理解](images/fig-real-learning-zh.svg)
*圖：依對談中「親手從零實作」建議歸納之學習路徑。*

她舉了從零實作 Transformer（目前大型語言模型常用的神經網路架構）的例子：逐步處理矩陣維度、各層設定與超參數（訓練前由人設定的數值），再自己跑小實驗。本文的理解是，背不背得出完整程式不是重點；實作時撞上的真實限制，才會讓人看懂系統怎麼連在一起。她也提到，自己寫部落格時會要求能解釋每一步，因為必須對寫下的句子和方程式負責。見 [28:54](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1734s)、[30:16](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1816s)。

本文建議把它變成一個練習：先請 AI 解釋，再選一小塊親手重做；刻意改一個設定，預測結果，接著執行並解釋差異；最後把自己的推理講給別人聽。**AI 可以協助排除障礙，但不必替你吞掉每一次思考。**Weng 自己也認為 AI 可以讓學習過程更順暢、更愉快。見 [30:51](https://www.youtube.com/watch?v=un-SX0Egcb8&t=1851s)。

### 觀影反思延伸：把這套想法帶進 AI 證照與資安實戰

> 說明：這場對談聚焦在 AI 研究與機器學習實作；以下將同一套學習檢驗帶到 **AI 證照備考** 與 **資安滲透測試（PT）**，屬於觀影後的延伸對照，並非講者或主持人原談內容。

「看懂 AI 的解釋，卻在遇到意外結果時答不出為什麼」，這件事不只發生在寫模型。其他需要動手和判斷的領域也有類似情況，只是檢驗自己是否理解的方式不同：

| 學習情境 | AI 帶來的「假學會」錯覺 | 脫離 AI 的真實檢驗方式 |
| --- | --- | --- |
| **從零實作 ML**（依 Weng 的例子延伸） | 看懂架構圖與範例程式，以為自己懂了 | 實際執行撞到維度報錯或 loss 不收斂；改一個超參數，先預測結果再跑小實驗對照 |
| **AI 證照備考**（如 iPAS AI 應用規劃師） | 刷題看 AI 解析一直點頭，背下名詞與關鍵字對應 | 遮住選項自己推導因果；針對錯題請 AI 改寫題幹情境重測；手算或用小腳本驗證混淆矩陣與權衡條件 |
| **資安／滲透測試（PT）實戰**（舉例） | 盲貼 AI 生成的 payload、只看漏洞摘要卻看不懂原始封包 | 僅在授權靶機下，先寫假設與預期回應，再送正常對照組與測試請求；遮掉摘要直接判讀原始 HTTP request／response（例如同為 `200` 卻回傳他人資料的存取控制問題，可對照 [CWE-639](https://cwe.mitre.org/data/definitions/639.html) 與 [OWASP A01](https://owasp.org/Top10/A01_2021-Broken_Access_Control)），並反查伺服器與 WAF 日誌 |

在資安實作裡還多一層限制：在練習環境跑錯 ML 實驗，可能浪費算力與時間；PT 若沒確認授權範圍就把 AI 給的指令往外打，可能中斷服務或觸法。而且測不出問題，也不代表系統真的安全。無論是在練模型、準備證照還是做安全測試，**AI 都可以幫你出題、拆解概念、加速排錯，但「先寫下自己的預測，再對照實際結果」這一步省不掉。**

## 結論：把省下的時間還給判斷

AI 讓一次研究能同時展開更多嘗試，評估和理解也跟著變得更急迫。從自我改進談到研究評測，繞回來的始終是同一組問題：**系統拿不拿得到可靠回饋，結果經不經得起獨立檢驗，人知不知道自己為什麼相信它。**

對個人而言，下一次 AI 給出看似完美的答案時，或許可以先留一個問題給自己：如果結果出乎意料，我能指出該從哪裡查起嗎？

<!-- GH_INDEX_CARDS -->

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Codex 統籌撰稿，AGY、Codex 與 Claude 協助研究及審查。影片字幕為機器產生，未對照原音，可能有誤。

[全文譯本](translation-zh.html)｜[雙語同步播放器](player.html)

## 來源清單

- [Lilian Weng on Recursive Self-Improvement & the Future of AI Research | SGLang Summit 2026](https://www.youtube.com/watch?v=un-SX0Egcb8)，LMSYS Org Official，2026-12-02；對談錄製於 2026-11-12。
- [SGLang Summit 2026 官方講者頁](https://www.sglang.io/summit)，活動講者與職稱。
- [OpenAI Board Forms Safety and Security Committee](https://openai.com/index/openai-board-forms-safety-and-security-committee/)，OpenAI，2024-05。
- [Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/)，Lilian Weng，2026-07-04。
- [Reward Hacking in Reinforcement Learning](https://lilianweng.github.io/posts/2024-11-28-reward-hacking/)，Lilian Weng，2024-11-28。
- [Gemini Deep Think achieves gold-medal standard at the International Mathematical Olympiad](https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/)，Google DeepMind，2025。
- [Research acceleration: The view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/)，OpenAI，2026-09-06。
- [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement)，Anthropic，2026-06-04。
- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)，METR，2025-07-10。
- [Research acceleration: The jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier/)，OpenAI，2026-11-18；錄製後發表之補充對照。
- [Palantir 與 Thinking Machines 導讀](https://lushinshang.github.io/palantir-ai-sovereignty/)，相關前篇。
