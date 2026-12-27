# 作業 7：實體關係圖（ERD）——內部資料設計

[← 回到專題首頁](README.md)｜[← 作業 6](hw6.md)

| 項目 | 內容 |
|---|---|
| 課程專題 | 臺灣地震風險評估 APP |
| 組別 | 第 18 組（一人一組） |
| 姓名 | 謝其展 |
| 學號 | C113196134 |
| 對應使用案例 | UC-01 所在地風險查詢、UC-02 位置選擇、UC-03 查詢條件調整、UC-05 風險地圖瀏覽、UC-08 驗證結果檢視、UC-16 範圍機率計算、UC-17 鄉鎮區判斷、UC-26 風險模型訓練回測；FR-7 最新地震更新（Worker 排程） |
| 設計依據 | 作業 3 需求（hw3.md）、作業 4 類別圖（hw4.md）、補充架構圖（uml-extra.md）、README 驗證結果 |

> **誠實註明**：本系統實際儲存不是關聯式資料庫（沒有 MySQL 之類的 DB，也沒有主鍵約束、交易或 SQL 查詢）。
> 依系統架構（uml-extra／hw3／hw4）：模型參數是離線訓練產出的參數檔、最新地震由 Cloudflare Worker 每 5 分鐘抓取累積在 KV、使用者狀態（位置／條件）只存在手機本機、機率在手機上即時計算。
> 下面的 ERD 是把這些實際資料對照成**邏輯設計**的實體與關係，方便用課程方法檢視資料結構；圖中的主鍵／外鍵與欄位型態是邏輯標示，不代表系統真的建了這些資料表。

---

## 1. ERD（Mermaid erDiagram）

```mermaid
erDiagram
    EARTHQUAKE_EVENT ||--o{ FEED_EVENT : "出現在快照中"
    FEED_SNAPSHOT ||--o{ FEED_EVENT : "包含事件"
    MODEL_VERSION ||--o{ GRID_CELL : "定義網格參數"
    MODEL_VERSION ||--o{ BACKTEST_RESULT : "被回測"
    TOWNSHIP |o--o{ PLACE : "所屬鄉鎮區可空"
    PLACE ||--o{ QUERY_RESULT : "查詢位置"
    QUERY_COND ||--o{ QUERY_RESULT : "查詢條件"
    MODEL_VERSION ||--o{ QUERY_RESULT : "計算依據"
    FEED_SNAPSHOT ||--o{ QUERY_RESULT : "最新地震依據"

    EARTHQUAKE_EVENT {
        string event_id PK "來源事件編號"
        datetime origin_time "發生時間"
        float latitude "緯度"
        float longitude "經度"
        float magnitude "規模"
        string source "來源氣象署或USGS"
    }
    FEED_SNAPSHOT {
        datetime fetched_at PK "Worker抓取時間每5分鐘"
        string data_status "正常或降級或已過期"
        int event_count "累積事件數"
    }
    FEED_EVENT {
        datetime fetched_at PK, FK "所屬快照"
        string event_id PK, FK "所屬事件"
    }
    MODEL_VERSION {
        string version PK "例如v1.2"
        datetime trained_until "訓練資料截止"
        string status "採用或未採用"
    }
    GRID_CELL {
        string version PK, FK "所屬模型版本"
        float lat_center PK "格中心緯度"
        float lon_center PK "格中心經度"
        float background_rate "平常期望數背景"
    }
    BACKTEST_RESULT {
        string version PK, FK "受測模型版本"
        string period PK "回測期間"
        float duration_days "回測時間長度天"
        float magnitude_min "回測規模門檻"
        float auc "AUC"
        float pred_over_actual "預測次數除以實際次數"
        float base_rate "基準機率"
    }
    TOWNSHIP {
        string county PK "縣市"
        string name PK "鄉鎮市區名"
    }
    PLACE {
        string place_key PK "本機目前位置單例"
        float latitude "降低精度後緯度"
        float longitude "降低精度後經度"
        string origin "GPS或縣市或地圖選點"
        string county FK "判斷出的縣市可空"
        string township FK "判斷出的鄉鎮區可空"
    }
    QUERY_COND {
        string cond_key PK "本機目前條件單例"
        float radius_km "半徑5至200"
        float duration_hours "時間1至720小時"
        float magnitude_min "規模門檻4至8"
    }
    QUERY_RESULT {
        string place_key PK, FK "查詢位置"
        string cond_key PK, FK "查詢條件"
        string version PK, FK "模型版本"
        datetime fetched_at PK, FK "資料快照"
        float prob_now "現在機率0至1"
        float prob_background "平常機率0至1"
        float ratio "倍數現在除以平常"
        float coverage "模型涵蓋率0至1"
        string status_level "狀態等級"
        string label "已驗證或外推估計"
    }
```

讀圖說明：`||--o{` 是「一對零或多」，`|o--o{` 是「零或一對零或多」（位置可能判斷不出鄉鎮區，只說「附近」，故 TOWNSHIP 對 PLACE 可空，hw3 FR-4）。標 `PK, FK` 的欄位同時是複合主鍵的一部分與外鍵，是組合實體的典型畫法（見第 3 節）。

---

## 2. 實體說明（對照實際儲存）

| 實體 | 是什麼 | 實際存在哪（對照） |
|---|---|---|
| EARTHQUAKE_EVENT 地震事件 | 目錄與最新地震的單筆事件（時間、位置、規模、來源） | 離線目錄檔（訓練用，UC-26）；最新事件由 Worker 抓取累積於 KV（FR-7） |
| FEED_SNAPSHOT 資料快照 | Worker 每 5 分鐘抓取的一批最新資料與其狀態（正常／降級／已過期，NFR-2） | Cloudflare KV；KV 每天寫入約 292 次，低於免費方案上限 1000 次（hw3 NFR-5） |
| FEED_EVENT 快照事件 | 哪一批快照包含哪一筆事件，拆解「事件↔快照」多對多關係的組合實體 | 邏輯對照：實際是 KV 中累積的事件集合，沒有這張關聯表 |
| MODEL_VERSION 模型版本 | 一次離線訓練產出的參數版本；v1.3 因與 v1.2 分不出差異未採用（README） | 參數檔，隨 APP 發布（uml-extra 架構：模型離線訓練） |
| GRID_CELL 模型網格 | 每格的平常期望數（背景），機率計算的基礎（UC-16） | 參數檔內；前端載入後在手機本機計算，伺服器不算模型（NFR-5） |
| BACKTEST_RESULT 回測結果 | 某模型版本在某期間、某條件下的 AUC、預測÷實際、基準機率（UC-08） | 離線回測產出，顯示於驗證頁；目前值：2015-01～2026-09、7 天、規模 5 以上，AUC 0.943、比值 0.97、基準約 0.09%（README） |
| TOWNSHIP 鄉鎮區 | 位置所屬行政區，判斷規則見 hw3 FR-4（UC-17） | 前端內建對照資料，手機本機判斷，不呼叫座標轉行政區服務（NFR-3） |
| PLACE 查詢位置 | 使用者目前位置（降低精度後：GPS 0.01°、地圖選點 0.001°，NFR-3） | 只存手機本機、不送出；本機只存一個目前位置（hw4 類別圖 `State` 組合 `Place`），故邏輯上是單例 |
| QUERY_COND 查詢條件 | 半徑／時間／規模門檻（預設 50 km、3 天、規模 5，UC-03） | 只存手機本機；放開滑桿（`change` 事件）才存（hw4）；本機只存一組目前條件（`State` 組合 `Cond`），故邏輯上是單例 |
| QUERY_RESULT 查詢結果 | 一次查詢算出的現在／平常／倍數／涵蓋率／等級／標籤 | 不儲存，手機即時計算後顯示（位置不送出、查詢不留紀錄） |

欄位約束（邏輯設計，數值引自 hw3）：`radius_km` 5～200、`duration_hours` 1～720（即 1 小時～30 天，圖中以小時為邏輯單位，畫面顯示小時／天）、`magnitude_min` 4～8；`prob_now`／`prob_background`／`coverage` 為 0～1（FR-1、FR-2），涵蓋率低於 0.5 時不顯示數字（FR-5）；`ratio`＝`prob_now` ÷ `prob_background`（FR-3）；`label` 在規模或時間超出回測範圍時為「外推估計」（FR-6）。

## 3. 組合實體（兩個以上，本設計三個）

組合實體＝由多個實體共同決定、拿掉任一邊就不存在、沒有獨立身分的實體；其主鍵由各邊的外鍵複合而成。本設計有三個：

1. **QUERY_RESULT（查詢結果）**：由 PLACE（哪裡）× QUERY_COND（什麼條件）× MODEL_VERSION（哪版模型）× FEED_SNAPSHOT（最新到哪批地震）共同決定，四個外鍵複合成主鍵。同一地點換條件、換模型或資料更新，結果就不同；它沒有自己的獨立編號。實際系統中它不落盤、即時計算，正符合「依附存在」的特性。
2. **GRID_CELL（模型網格）**：由 MODEL_VERSION × 網格位置（格中心經緯度）共同決定——同一格座標在不同模型版本下參數不同，版本被淘汰（如 v1.3 未採用）時，該版本的全部網格一起不存在。對應 hw4 類別圖的組合關係（實心菱形：整體消失、部分也消失）。
3. **FEED_EVENT（快照事件）**：EARTHQUAKE_EVENT 與 FEED_SNAPSHOT 是多對多（一批快照含多筆事件；同一事件會出現在後續多批累積快照中），依正規化原則拆出這個組合實體，兩個外鍵複合成主鍵，避免在事件或快照任一邊塞重複清單。

BACKTEST_RESULT 的主鍵（模型版本＋回測期間）同樣是複合鍵，屬同類依附實體：同一版模型可在多個期間回測，結果依附於受測版本存在。

## 4. 關係與基數說明

| 關係 | 基數 | 理由 |
|---|---|---|
| MODEL_VERSION → GRID_CELL | 1 對多 | 一版模型定義全部網格的參數；網格依附版本存在（組合） |
| MODEL_VERSION → BACKTEST_RESULT | 1 對多 | 同一版可在多個期間／條件回測（如全期間、2021 起封存窗，README） |
| EARTHQUAKE_EVENT ↔ FEED_SNAPSHOT | 多對多，經 FEED_EVENT 拆解 | 一批快照含多筆事件；同一事件出現在後續多批累積快照中 |
| PLACE／QUERY_COND／MODEL_VERSION／FEED_SNAPSHOT → QUERY_RESULT | 各 1 對多 | 一次查詢用一個位置、一組條件、一版模型、一批資料；同一組合可重複查詢，但結果不儲存 |
| TOWNSHIP → PLACE | 0..1 對多 | 一個鄉鎮區可包含多個查詢位置；位置也可能判斷不出區名（說「附近」，FR-4），故 PLACE 的縣市／鄉鎮外鍵可空；鄉鎮以「縣市＋鄉鎮名」複合主鍵，避免不同縣市同名鄉鎮混淆 |

## 5. 限制

- 本 ERD 為邏輯對照：實際為參數檔＋Cloudflare KV＋手機本機儲存，沒有主鍵約束、交易或 SQL 查詢；欄位型態與 `place_key`／`cond_key` 等邏輯鍵是設計標示，不是實際資料表欄位。PLACE／QUERY_COND 在本機各只存一份目前值（單例），圖中畫成實體是為了表達查詢結果的組成。
- EARTHQUAKE_EVENT 只列作業文件（hw3／hw4／README）確認系統用到的欄位（時間、經緯度、規模、來源）；深度、測站等來源資料可能有的欄位，文件未載明系統有使用，本頁不列入、不宣稱已儲存。
- FEED_EVENT 是邏輯拆解：實際 KV 存的是 Worker 累積的最新事件集合（FR-7、NFR-5），不是逐批的關聯表；快照狀態（正常／降級／已過期）對應 hw3 NFR-2 的降級與過期標示規則。
- QUERY_RESULT 不儲存是刻意的隱私設計（位置不送出、查詢不留紀錄，NFR-3），不是漏做。
