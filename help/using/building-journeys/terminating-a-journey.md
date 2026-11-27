---
product: adobe campaign
title: 結束歷程
description: 瞭解如何終止歷程
badge: label="舊版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2d1b9d6b-0a53-436c-b251-ce77cb931aaa
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 18%
---
# 結束歷程


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_


**[!UICONTROL Stop]**&#x200B;和&#x200B;**[!UICONTROL Close to new entrances]**&#x200B;選項可讓您終止&#x200B;**即時**&#x200B;歷程。 關閉歷程涉及&#x200B;**在歷程中新客戶的到達被封鎖**，並且已經在歷程中進入的客戶能夠體驗到它的結尾。 這是結束歷程的最建議方式，因為它為客戶提供最佳體驗。 停止歷程涉及已經進入歷程的人員都在進度中停止。 歷程已基本關閉。

>[!NOTE]
>
>請注意，您無法繼續已關閉或已停止的歷程。
>
>此[區段](../building-journeys/journey.md#ending_a_journey)中描述了歷程結束的概念。

## 關閉歷程

您可以手動關閉歷程，以確保已進入歷程的客戶可完成其路徑，但新使用者無法進入歷程。

關閉時，歷程的狀態將為&#x200B;**[!UICONTROL Closed (no entrance)]**。 在預設全域逾時30天後，歷程將切換為&#x200B;**已完成**&#x200B;狀態。 請參閱[本章節](../building-journeys/changing-properties.md#entrance)。

無法重新啟動或刪除已關閉的歷程版本。 您可以建立其新版本或加以複製。 只能刪除已完成的歷程。

您可以在歷程清單中暫留在歷程上時，按一下&#x200B;**[!UICONTROL Close to new entrances]**&#x200B;以關閉歷程。

![](../assets/do-not-localize/journey-finish-quick-action.png)

您也可以：

1. 在&#x200B;**[!UICONTROL Home]**&#x200B;中，按一下您要關閉的歷程。
1. 在右上方，按一下向下箭頭。

   ![](../assets/finish_drop_down_list.png)

1. 按一下 **[!UICONTROL Close to new entrances]**。 對話方塊隨即顯示。
1. 按一下 **[!UICONTROL Close to new entrances]** 確認。

## 停止歷程

當發生緊急狀況且所有處理作業需要在歷程中立即結束時，您可以停止歷程。

無法重新啟動停止的歷程版本。

停止時，歷程的狀態將為&#x200B;**[!UICONTROL Stopped]**。

您可以停止歷程（例如，如果行銷人員發現歷程鎖定了錯誤的對象，或應該傳送訊息的自訂動作無法正常運作……），方法是按一下&#x200B;**[!UICONTROL Stop]**，同時停留在歷程清單中的歷程上。

![](../assets/do-not-localize/journey-stop-quick-action.png)

您也可以：

1. 在&#x200B;**[!UICONTROL Home]**&#x200B;中，按一下您要停止的歷程。
1. 在右上方，按一下向下箭頭。

![](../assets/finish_drop_down_list.png)

1. 按一下 **[!UICONTROL Stop]**。 對話方塊隨即顯示。
1. 按一下 **[!UICONTROL Stop]** 確認。
