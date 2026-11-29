# 補充設計圖

[← 回到專題首頁](README.md)

這一頁收錄作業 3、4 沒有直接用到、但說明系統設計的圖。

## 系統架構

模型離線訓練，機率在使用者的手機上計算；位置不會送出。

![系統架構](images/01-architecture.png)

## ECB 三層架構

邊界＝畫面、控制＝規則與流程、實體＝資料。只有相鄰的層可以直接溝通。

![ECB 三層架構](images/03-ecb.png)

自評：計算核心 `hazard.ts` 與畫面分開，可單獨測試；缺點是 `main.ts` 同時處理流程與組畫面。

## 狀態機圖

定位狀態：

![定位狀態](images/08-state-locate.png)

風險等級（門檻 1.5／3／10 事先定好）：

![風險等級狀態](images/09-state-level.png)

## 元件圖

![元件圖](images/10-component.png)

## 部署圖

![部署圖](images/11-deployment.png)

---

> 圖中的元件分類（例如哪些檔案算「控制」）是作者自己的判斷。
