---
product: adobe campaign
title: 使用進階運算式編輯器
description: 瞭解如何建立進階運算式
badge: label="舊版" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 724ae59e-d1b5-4de9-b140-d37064e22ac6
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '555'
ht-degree: 10%
---
# 進階運算式範例


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_


進階運算式編輯器可用來建立條件，以允許您篩選歷程中的使用者。 這些條件能讓您鎖定時間、日期、位置、持續時間或動作（例如購買或放棄購物車）的使用者，以便在歷程中重新鎖定他們。

>[!NOTE]
>
>事件以@開頭，資料來源以#開頭。

## 在體驗事件上建立條件

進階運算式編輯器必須對時間序列執行查詢，例如購買清單或訊息的過去點按。 無法使用簡單編輯器執行此類查詢。

體驗事件會以反向時間順序的集合形式從Adobe Experience Platform中擷取，因此：

* 第一個函式將傳回最近的事件
* 最後一個函式會傳回最舊的一個函式。

例如，假設您想要將目標定位為過去7天內放棄購物車的客戶，以便在客戶接近商店時傳送訊息，提供他們想要的店內商品優惠。

**您需要建置下列條件：**

首先，鎖定瀏覽過線上商店但在過去7天內未完成訂單的客戶。

<!--
**This expression looks for a specified value in a string value:**

`In ("addToCart", #{field reference from experience event})`
-->

**此運算式會尋找此使用者在過去7天中指定的所有事件：**

接著，系統會選取所有未轉換為completePurchase的購物車事件。

>[!NOTE]
>
>若要在運算式中快速插入欄位，請按兩下編輯器左側面板中的欄位。

指定的時間戳記會作為日期時間值，第二個是天數。

```json
        in( "addToCart", #{ExperiencePlatformDataSource
                        .ExperienceEventFieldGroup
                        .experienceevent
                        .all(
                        inLastDays(currentDataPackField.timestamp, 7 ))
                        .productData
                        .productInteraction})
        and
        not(in( "completePurchase", #{ExperiencePlatformDataSource
                        .ExperienceEventFieldGroup
                        .experienceevent
                        .all(
                        inLastDays(currentDataPackField.timestamp, 7 ))
                        .productData
                        .productInteraction}))
```

此運算式會傳回布林值。

**現在讓我們建置運算式，檢查產品是否有庫存**

* 在「詳細目錄」中，此運算式會尋找產品的數量欄位，並指定數量欄位應大於0。

`#{Inventory.fieldgroup3.quantity} > 0`

* 在右側會指定必要的值，在這裡，我們需要擷取存放區的位置，該位置會從事件「EndaysLumaStudio」的位置對應：

`#{ArriveLumaStudio._acpevangelists1.location.location}`

* 並使用函式`first`指定SKU以擷取最近的「addToCart」互動：

  ```json
      #{ExperiencePlatformDataSource
                      .ExperienceEventFieldGroup
                      .experienceevent
                      .first(
                      currentDataPackField
                      .productData
                      .productInteraction == "addToCart"
                      )
                      .SKU}
  ```

從該位置，您可以在歷程中針對產品不在商店時新增另一個路徑，並傳送包含參與選件的通知。 相應地設定訊息，並使用個人化資料來增強訊息目標。

## 使用進階運算式編輯器的字串處理範例

**條件**

此條件只會擷取「Arlington」中觸發的地理柵欄事件：

```json
        @{GeofenceEntry
                    .placeContext
                    .POIinteraction
                    .POIDetail
                    .name} == "Arlington"
```

說明：這是嚴格的字串比較（區分大小寫），相當於簡單模式中的查詢，其使用`equal to`並勾選`Is sensitive`。

取消勾選`Is sensitive`的相同查詢將在進階模式下產生下列運算式：

```json
        equalIgnoreCase(@{GeofenceEntry
                        .placeContext
                        .POIinteraction
                        .POIDetail
                        .name}, "Arlington")
```

**在動作中**

下列運算式可讓您在動作個人化欄位中定義CRM ID：

```json
substr(
   @{MobileAppLaunch
   ._myorganization
   .identification
   .crmid},
   1, 
   lastIndexOf(
     @{MobileAppLaunch
     ._myorganization
     .identification
     .crmid},
     '}'
   )
)
```

說明：此範例使用`substr`和`lastIndexOf`函式，移除在行動應用程式啟動事件中傳遞之CRM ID所括的大括弧。

如需如何使用進階運算式編輯器的詳細資訊，請觀看[此影片](https://experienceleague.adobe.com/docs/platform-learn/tutorials/journey-orchestration/create-a-journey.html?lang=zh-Hant)。
