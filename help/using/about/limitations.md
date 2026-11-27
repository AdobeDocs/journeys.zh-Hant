---
product: adobe campaign
title: Journey Orchestration限制
description: 進一步瞭解Journey Orchestration限制
badge: label="舊版" type="Informative"
feature: Journeys
role: User
level: Beginner
exl-id: fef039ae-c04d-4198-a082-4be27710255f
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '638'
ht-degree: 60%
---
# 限制 {#limitations}


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_



以下是使用Journey Orchestration的相關限制。

## 一般歷程護欄 {#journeys-guardrails-journeys}

* 歷程中的活動數限定為最多 50 個。 活動數會顯示於歷程畫布的左上方區段。
* 一個組織的&#x200B;**即時歷程**&#x200B;數限定每個沙箱最多 100 個。 當達到此限制時，您無法再發佈新歷程。

## 一般動作限制

* 如果出現錯誤，將系統地執行三次重試。 您無法根據收到的錯誤訊息調整重試次數。 
* 內建&#x200B;**回應**&#x200B;事件可讓您對開箱即用的動作做出回應（請參閱此[頁面](../building-journeys/reaction-events.md)）。 如果要對透過自訂動作傳送的訊息做出反應，則需設定專用事件。 

## 歷程版本限制 {#journey-versions-limitations}

* 從 v1 中的事件活動開始的歷程無法從其他版本中的事件開始。 您無法透過&#x200B;**細分資格篩選**&#x200B;事件開始歷程。
* 在 v1 中，以&#x200B;**細分資格篩選**&#x200B;活動開始的歷程在後續版本中必須一律以&#x200B;**細分資格篩選**&#x200B;開始。
* 在&#x200B;**區段資格** （第一個節點）中選擇的區段和名稱空間在新版本中無法變更。
* 所有歷程版本中的重新進入規則必須相同。

## 細分資格篩選 {#segment-qualification}

* 由於輸送量限制，**區段資格**&#x200B;活動不能與Adobe Campaign Standard異動訊息結合使用。 請參閱[Adobe Campaign Standard產品說明](https://helpx.adobe.com/tw/legal/product-descriptions/campaign-standard.html)。 
 

## 自訂動作限制

* 自訂動作 URL 不支援動態參數。 
* 僅支援POST和PUT呼叫方法。 
* 查詢參數或標題的名稱不得以「.」開頭 或「$」。 
* 不允許IP位址。 
* 內部Adobe位址(.adobe.) 是不允許的。
 

## Adobe Campaign動作限制

* 對於特定執行個體，Adobe Campaign Standard交易式訊息每小時最大規模為50,000則訊息。 請參閱[Adobe Campaign Standard產品說明](https://helpx.adobe.com/tw/legal/product-descriptions/campaign-standard.html)。 
 

## 事件限制

* 對於系統產生的事件，必須先在Journey Orchestration中設定用於啟動客戶歷程的串流資料，才能取得唯一的協調流程ID。 此協調流程 ID 必須附加至傳入 Adobe Experience Platform 的串流裝載。 此限制不適用於規則型事件。
 

## 資料來源限制

* 可在客戶歷程中利用外部資料來源即時查詢外部資料。 這些來源必須可透過 REST API 使用、支援 JSON 並且能夠處理大量請求。

## 與設定檔建立同時開始的歷程 {#journeys-limitation-profile-creation}

在 Adobe Experience Platform 中建立/更新以 API 為基礎的輪廓會有延遲。 對於第 95 個百分位數的請求，服務層級目標 (SLT) 從接收到統一輪廓的延遲時間小於 1 分鐘，每秒請求量為 20K (RPS)。

如果在建立設定檔的同時觸發歷程，並立即從設定檔服務檢查/擷取資訊，則可能無法正常運作。

您可以從以下兩種解決方案中選擇一種：

* 在第一個事件後新增等待活動，為 Adobe Experience Platform 提供執行攝取至輪廓服務所需的時間。

* 設定不會立即運用輪廓的歷程。 例如，如果歷程的設計是要確認帳戶的建立，則體驗事件可能包含傳送第一個確認訊息（名字、姓氏、電子郵件地址等）所需的資訊。
