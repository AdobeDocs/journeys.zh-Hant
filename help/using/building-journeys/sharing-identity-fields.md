---
product: adobe campaign
title: journeyStep 事件識別欄位
description: journeyStep 事件識別欄位
badge: label="舊版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 9c0ff38f-51dd-40bd-8c19-d142b9c23308
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 58%
---
# journeyStep 事件識別欄位 {#sharing-identity-fields}


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_


此Mixin專用於journeyStepEvent：此事件與歷程相關，且沒有identityMap，無法描述設定檔身分（如有）。

若為journeyStepEvent，我們還需要新增與身分相關的欄位：

## profileID

設定檔識別碼

型別：字串

## profileNamespace

設定檔識別碼名稱空間

型別：字串
