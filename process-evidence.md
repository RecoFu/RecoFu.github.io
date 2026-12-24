# Reco Fu｜透過細節提早知道，建框架、立規矩，證明後才能根治或放棄

我很少慌，因為事情就是會來，我透過很多細節能提早知道。問題來了，我自然建框架、立規矩，把因果與證據弄清楚並證明掉，然後才決定根治或放棄。

不遮掩，不誇大，不自卑，不自大；也許值得驕傲。而我也會很好奇——在那個當下、面對那個狀況，你會怎麼做？為什麼？

數字可假，摩擦滑價不能假。以下每段，證據在哪、弱點在哪，都寫明。

## VMQ 案｜2016
細節先到：VM 隨機斷網、host 正常、同 host 部分死亡部分存活，存活者在 cluster 內遷移湧動，無規律。
架構：無停機窗口，一邊開車一邊修車；什麼資料都收，用 Splunk 篩，感測器佈建。
證明：廠商推諉，新加坡上海雙線同時聯絡，窮盡收集自證 Broadcom VMQ 驅動缺陷，原廠重現承認更版。整體效能約 85% 是估計、無法統計，不寫量測值。
處置：逐批更新驗證，服務沒停，約兩百機櫃（估計）、10 domains。
戰損：逐批更換耗時，董事會第一時間質疑我，報告處置、經濟效益評估方法與測試結果。

## 勒索案｜2015
細節先到：八月起已知勒索病毒存在。「每日待辦」純文字檔置 NAS 主目錄，不設權限管制，過防火牆對外開放讀寫，IT 五人每小時更新當白板。12/08 白板異常。為什麼敢把檔案對外全開，可以問我。
架構：離線、驗互備、隔離、逐台確認，產線不停是硬約束。
證明：當年誤標 Crypt0L0cker，log 保存十年證明 CryptoWall 4.0，我自己修正。事實與推估分開寫。
處置：隔天根因報告，沒有跳過隔離驗證搶快。
戰損：一台觸發，波及 3 部門約 10G，損失一天，產線沒停。偵測慢了一夜，被動 canary 的極限就是隔日發現。

## 小鼠案｜2012–2020 無人全自動交易專案
細節先到：2012 全世界瘋馬雅末日，我只花半月薪 5 萬監控市場實驗，買資訊不買報酬。
架構：分艙封頂、外部盯部位、封存，人在海外系統照跑，無 hard stop-loss 是事實不修飾。
證明：1,427 trades（2013–2019）逐筆封存可查，原始紀錄在 GitHub。
處置：證明不了就停，門檻事先定。
戰損：2012 入金 5 萬、累計入金 41 萬、2019 峰值約 135 萬、2020-03-18 約 97% 回撤自動清算。

## AWS 案｜2020.05–08
細節先到：約 50 台 AWS 容量重調，監控看得到指標狀態，看不到業務正確性。
架構：新建 Region，批次線上轉移，我負責架構監控，Prometheus／Grafana。
證明：每批驗收判定不能由監控代替，作法面談說明；NDA 方法公開、原始資料不外帶。
處置：驗證通過才收尾，不跳批。
戰損：額度需求低於實體機規模、細節接案保密；殘留就是監控極限本身。

## 證據鏈作法
合規稽核要的不是標準名稱，是文件、紀錄與現場對得起來。證據保全不等於證據公開。

## 時間軸
1987–1993 南開電機五專副學士｜1993–2000 FidoNet 節點 6:722/228｜1994–1995 工兵學校資訊兵｜1996–1998 中華電信 PBX｜1999–2003 金融電信與 3G 整合｜2003–2010 量化系統研發與顧問專案｜2010–2016 跨國製造業基礎設施（越南／泰國／柬埔寨）｜2016–2017 跨國線上平台 SRE｜2017.08–2018.05 NDA and consulting transition｜2018–2020 量化與顧問專案｜2020.05–08 雲端容量重調與跨區遷移｜2021–2022 柬埔寨 MIS｜2022–2026 AI 系統整合與治理稽核架構。一生獨自前進，還沒停下。

## 服務範圍
營運不中斷的故障診斷、判定與證據保全。我已習慣 AI 團隊，管理職以顧問性質為主。

Reco Fu · 台中／遠距 · LinkedIn in/recofu · GitHub RecoFu


---

# Reco Fu | See early through details. Frame. Set rules. Prove first, then fix at the root or walk away.
I rarely panic. Trouble always comes, and details tell me early. When it hits, I build a frame, set rules, and prove the cause with evidence. Only then do I fix it at the root or walk away.

Nothing hidden. Nothing inflated. Neither self-effacing nor arrogant. Perhaps worth a quiet pride. And I am curious: in that moment, facing those facts, what would you have done? Why?

Numbers can be faked. Friction and slippage cannot. Below, every case states both the proof and the weakness.

VMQ Case | 2016
Signal: VMs dropped network at random while hosts stayed healthy. On the same host, some VMs died and others lived. Survivors migrated across the cluster with no clear pattern.
Frame: No downtime window. We fixed the car while driving. Deployed sensors, collected everything, and filtered with Splunk.
Proof: Vendors blamed each other. I worked both Singapore and Shanghai lines at once, gathered exhaustive logs, and proved a Broadcom VMQ driver defect. The vendor reproduced it, admitted fault, and patched it. Overall capacity (~85%) was an estimate, not a measured metric.
Action: Patched and verified in batches. Service never stopped across ~200 racks (estimated) and 10 domains.
Cost: Batch rollouts took time. The board questioned me first. I presented the plan, cost-benefit method, and test results.

Ransomware Case | 2015
Signal: I knew of ransomware threats since August. Placed a plain-text "Daily To-Do" file in the NAS root with no permissions, open for read/write through the firewall. Five IT staff updated it hourly as a whiteboard. On Dec 8, the file was encrypted. Ask me why I dared leave it open.
Frame: Take offline, verify backups, isolate, check machine by machine. Keeping the production line running was a hard rule.
Proof: Logged as Crypt0L0cker at the time. Kept the logs for ten years, re-checked, and self-corrected to CryptoWall 4.0. Facts and estimates stay separate.
Action: Delivered the root-cause report the next day. Never skipped isolation checks for speed.
Cost: One PC triggered it. Hit 3 departments (~10 GB). Lost one day of data; production never stopped. Detection lagged by one night—the built-in limit of a passive canary.

Mouse Case | 2012–2020 Unattended Algo Trading
Signal: In 2012, the world chased the Mayan apocalypse. I put half a month's pay (50K) into a live market experiment—buying data, not returns.
Frame: Ring-fenced capital, external position monitoring, full logs. Ran unattended while I worked overseas. No hard stop-loss—stated as fact, not excused.
Proof: 1,427 trades (2013–2019) logged line by line. Raw records are public on GitHub.
Action: Stopped when proof failed. Thresholds were set in advance.
Cost: 50K initial, 410K total in, ~1.35M peak (2019), ~97% drawdown and auto-liquidation on 2020-03-18.

AWS Case | 2020.05–08
Signal: ~50 AWS instances resized and migrated. Monitoring shows system metrics, not business correctness.
Frame: Built new Regions for phased live migration. I owned the monitoring architecture (Prometheus / Grafana).
Proof: Monitoring cannot replace batch sign-off. Method shared in interviews; under NDA, structure is public, raw data stays behind.
Action: Closed each batch only after verification. No skipped steps.
Cost: Quota was lower than bare-metal scale; client details under NDA. Residual risk: the blind spot of monitoring itself.

Evidence Chain
Compliance audits do not care about standard names. They care that documents, logs, and reality match. Preserving evidence is not publishing it.

Timeline
1987–1993 Associate Degree, Electrical Engineering, Nan Kai Junior College | 1993–2000 FidoNet Node 6:722/228 | 1994–1995 IT Specialist, Army Engineer School | 1996–1998 Chunghwa Telecom PBX | 1999–2003 Financial Telecom & 3G Integration | 2003–2010 Quantitative Systems & Consulting | 2010–2016 Overseas Manufacturing Infrastructure (Vietnam / Thailand / Cambodia) | 2016–2017 Global Online Platform SRE | 2017.08–2018.05 NDA and Consulting Transition | 2018–2020 Quantitative & Consulting Projects | 2020.05–08 Cloud Capacity Resizing & Cross-Region Migration | 2021–2022 Cambodia MIS | 2022–2026 AI Systems Integration & Governance Audit Architecture. Moving forward alone, still going.

Scope
Non-disruptive fault diagnosis, root-cause judgment, and evidence preservation. Experienced with AI teams; management roles are advisory only.

Reco Fu · Taichung / Remote · LinkedIn in/recofu · GitHub RecoFu
