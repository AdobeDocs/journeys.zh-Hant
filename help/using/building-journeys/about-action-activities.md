---
product: adobe campaign
title: 關於動作活動
description: 瞭解動作活動
badge: label="舊版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 5436602f-af7a-41db-8b10-d3d28a6d0cd0
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '232'
ht-degree: 44%
---
# 關於動作活動 {#concept_hbj_hrt_52b}


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_



從浮動視窗的畫面左側，**[!UICONTROL Events]**&#x200B;和&#x200B;**[!UICONTROL Orchestration]**&#x200B;下方會顯示&#x200B;**[!UICONTROL Actions]**&#x200B;類別。

![](../assets/journey58.png)

這些活動代表不同的可用通訊通道。 您可以將其合併，以建立跨管道情境。

如果您有Adobe Campaign Standard，則可使用下列現成的動作活動： **[!UICONTROL Email]**、**[!UICONTROL Push]**&#x200B;和&#x200B;**[!UICONTROL SMS]**。 請參見[此頁面](../building-journeys/using-adobe-campaign-actions.md)。

如果您已設定自訂動作，它們也會顯示在這裡（請參閱[此頁面](../building-journeys/using-custom-actions.md)）。

將動作活動拖放到畫布中時，您可以定義&#x200B;**[!UICONTROL Label]**。 這可讓您將尾碼新增至動作名稱，該動作名稱將會顯示在畫布的活動下方。 如果您在歷程中多次使用相同的動作，且想要更輕鬆地識別它們，這會很有用。 報告也會更容易閱讀。 您也可以新增選用的&#x200B;**[!UICONTROL Description]**。

![](../assets/journey59bis.png)

當動作或條件發生錯誤時，個人的歷程就會停止。 唯一能讓它繼續的方法就是勾選方塊 **[!UICONTROL Add an alternative path in case of a timeout or an error]**。 請參閱[本節](../building-journeys/using-the-journey-designer.md#paths)。
