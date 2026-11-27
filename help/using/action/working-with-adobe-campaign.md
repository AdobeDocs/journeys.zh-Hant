---
product: adobe campaign
title: 使用Adobe Campaign
description: 瞭解Adobe Campaign動作
badge: label="舊版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: c7e08542-fde8-4072-a697-42d35d6c58ba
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
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '367'
ht-degree: 17%
---
# 使用 Adobe Campaign Standard {#using_adobe_campaign_standard}


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_


您可以使用Adobe Campaign Standard的「交易訊息」功能來傳送電子郵件、推播通知和簡訊。

[!DNL Journey Orchestration]隨附立即可用的動作，可連線至Adobe Campaign Standard。

必須發佈Campaign Standard交易式訊息及其相關事件，才能在Journey Orchestration中使用。 如果事件已發佈，但訊息尚未發佈，將無法在Journey Orchestration介面中看見。 如果訊息已發佈，但其關聯事件尚未發佈，則會顯示在Journey Orchestration介面中，但將無法使用。

>[!NOTE]
>
>設定Adobe Campaign Standard整合後，Adobe Campaign Standard動作就會自動定義每5分鐘4000次呼叫的上限規則。 此量度與Adobe Campaign Standard交易式訊息的官方量度相對應。
>
>在[Adobe Campaign Standard產品說明](https://helpx.adobe.com/tw/legal/product-descriptions/campaign-standard.html)中進一步瞭解異動訊息SLA。

以下是設定它的步驟：

1. 從&#x200B;**[!UICONTROL Actions]**&#x200B;清單中，按一下內建&#x200B;**[!UICONTROL AdobeCampaignStandard]**&#x200B;動作。 動作設定窗格會在畫面右側開啟。

   ![](../assets/actioncampaign.png)

1. 複製您的Adobe Campaign Standard執行個體URL並貼到&#x200B;**[!UICONTROL URL]**&#x200B;欄位中。

1. 按一下&#x200B;**[!UICONTROL Test the instance URL]**&#x200B;以測試執行個體的有效性。

   >[!NOTE]
   >
   >此測試會驗證：
   >
   >主機為「.campaign.adobe.com」、「.campaign-sandbox.adobe.com」、「.campaign-demo.adobe.com」、「.ats.adobe.com」或「.adls.adobe.com」。
   >
   >URL以https開頭，
   >
   >與此Adobe Campaign Standard例項關聯的組織與Journey Orchestration的組織相同。

設計歷程時，**[!UICONTROL Action]**&#x200B;類別中將提供三個動作： **[!UICONTROL Email]**、**[!UICONTROL Push]**、**[!UICONTROL SMS]** （請參閱[使用Adobe Campaign動作](../building-journeys/using-adobe-campaign-actions.md)）。 **回應事件**&#x200B;也可讓您對訊息點按、開啟等做出回應（請參閱[回應事件](../building-journeys/reaction-events.md)）。

![](../assets/journey58.png)

如果您使用協力廠商系統來傳送訊息，則需要新增及設定自訂動作。 請參閱[關於自訂動作組態](../action/about-custom-action-configuration.md)。
