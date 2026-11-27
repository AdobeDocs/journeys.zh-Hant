---
product: adobe campaign
title: inSegment
description: 瞭解中的函式
badge: label="舊版" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 7f756ec5-d787-4024-aaf8-5b4f1d4ddece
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
source-wordcount: '203'
ht-degree: 6%
---
# inSegment {#inSegment}

檢查個人是否屬於指定區段。

>[!NOTE]
>
>您最多可以擷取100個區段。

區段名稱必須是字串常數。 它不能是欄位參考或運算式。

區段是在[Adobe Experience Platform](https://platform.adobe.com/segment/overview)中定義。 運算式編輯器提供自動完成的區段清單。

區段可以有三種狀態：

* existing：實體繼續位於區段中。
* 已實現：實體正在進入區段。
* 已退出：實體正在退出區段。

只有具有&#x200B;**已實現**&#x200B;和&#x200B;**現有**&#x200B;區段參與狀態的個人才會被視為區段的成員。 如需如何評估區段的詳細資訊，請參閱[Segmentation Service檔案](https://experienceleague.adobe.com/docs/experience-platform/segmentation/tutorials/evaluate-a-segment.html?lang=zh-Hant#interpret-segment-results)。

`IF inSegment('segmentName') == true`表示您擁有segmentMembership且狀態為entered/existing。

`ELSE inSegment('segmentName') == false`表示您擁有退出狀態的segmentMembership。

## 類別

Adobe Experience Platform

## 函式語法

`inSegment(<parameter>)`

## 參數

| 參數 | 說明 | 類型 |
|--- |--- |--- |
| 區段 | 區段名稱 | `<string>` |

## 簽章與傳回的型別

`inSegment(<string>)`

傳回布林值。

## 範例

`inSegment("men over 50")`

說明：

如果歷程執行個體中的個人屬於名為「50歲以上的人」的Adobe Experience Platform區段，則函式將傳回&#x200B;**[!UICONTROL true]**，否則會傳回&#x200B;**[!UICONTROL false]**。
