---
product: adobe campaign
title: 存取權管理
description: 進一步瞭解存取管理。
badge: label="舊版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: a551efa5-c0d8-4138-96ca-fb407fad8c59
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
source-wordcount: '934'
ht-degree: 88%
---
# 存取權管理{#concept_rfj_wpt_52b}


>[!CAUTION]
>
>**正在尋找 Adobe Journey Optimizer**？ 按一下[這裡](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"}以取得 Journey Optimizer 文件。
>
>
>_本文件指的是已由 Journey Optimizer 取代的舊版 Journey Orchestration 資料。 如果您對 Journey Orchestration 或 Journey Optimizer 的存取權有任何疑問，請聯絡您的帳戶團隊。_



## 關於存取權管理 {#about-access-management}

[!DNL Journey Orchestration] 可讓您指派一組權限給您的使用者，以定義使用者可存取的介面部分。

這些許可權可由具有Admin Console存取許可權的管理員加以管理。 如需Admin Console的詳細資訊，請參閱[企業和團隊管理指南](https://helpx.adobe.com/tw/enterprise/managing/user-guide.html)。

若要存取 [!DNL Journey Orchestration]，使用者必須：

* 與 [!DNL Journey Orchestration] 權限相關聯之 [!DNL Journey Orchestration] **[!UICONTROL product profile]** 的一部分。
* [!DNL Adobe Experience Platform]&#x200B;**[!UICONTROL product profile]** 的一部分。 沒有強制性的權限。 使用者應具有從 [!DNL Journey Orchestration] 介面建立及編輯平台區段的 **[!UICONTROL profile management]** 權限。 如需關於此項目的詳細資訊，請參閱此[頁面](https://experienceleague.adobe.com/docs/experience-platform/access-control/home.html?lang=zh-Hant#adobe-admin-console)。

在Admin Console中，您可以將下列其中一個現成可用的產品設定檔指派給使用者：

* **[!UICONTROL Limited Access User]**：對歷程及報告具有唯讀存取權限的使用者。 此產品設定檔包含下列權限：
  * 閱讀歷程
  * 閱讀報告

* **[!UICONTROL Administrators]**：具有管理功能表存取權限的使用者，可管理歷程、事件及報告。 此產品設定檔包含下列權限：
  * 管理歷程
  * 發佈歷程
  * 管理事件、資料來源及動作
  * 管理報告

  >[!NOTE]
  >
  >**[!UICONTROL Administrators]** 是唯一可在 Adobe Campaign Standard 中建立、編輯及發佈交易訊息（或訊息範本）的產品設定檔。 如果您使用Adobe Campaign Standard在歷程中傳送訊息，則需要此產品設定檔。 請勿在Admin Console中重新命名。

* **[!UICONTROL Standard User]**：具有基本存取權限的使用者，例如歷程管理。 此產品設定檔包含下列權限：
  * 管理歷程
  * 發佈歷程
  * 管理報告
  * 讀取事件、資料來源及動作

如果現成可用的輪廓權限不足，而無法管理使用者，您也可以建立自己的產品設定檔。
必須一律將使用者連結至產品設定檔，如此可讓您指派特定的內建權限，例如：

* **[!UICONTROL Read journeys]**
* **[!UICONTROL Read reports]**
* **[!UICONTROL Manage events, data sources and actions]**
* **[!UICONTROL Read events, data sources and actions]**
* **[!UICONTROL Manage journeys]**
* **[!UICONTROL Publish journeys]**
* **[!UICONTROL Manage reports]**

您可以在下方找到權限及 [!DNL Journey Orchestration] 不同功能之間的相容性。

![](../assets/do-not-localize/journey_permission.png)

## 建立產品設定檔 {#create-product-profile}

[!DNL Journey Orchestration] 可讓您建立自己的產品設定檔，並將一組權限和沙箱指派給您的使用者。 使用產品設定檔，您可以授權或拒絕存取介面中的特定功能或物件。

如需如何建立和管理沙箱的詳細資訊，請參閱 [Adobe Experience Platform 文件](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/user-guide.html?lang=zh-Hant)。

若要建立產品設定檔並指派一組權限和沙箱：

1. 在Admin Console中，選取&#x200B;**[!UICONTROL Journey Orchestration]**。 在 **[!UICONTROL Product profile]** 索引標籤中，按一下 **[!UICONTROL New Profile]**。

   ![](../assets/do-not-localize/user_management_5.png)

1. 為您的新產品設定檔新增 **[!UICONTROL Profile Name]** 及 **[!UICONTROL Description]**。 如果您希望輪廓的 **[!UICONTROL Display name]** 是不同的，請取消核取 **[!UICONTROL Same as Profile Name]** 並在 **[!UICONTROL Display name]** 中輸入內容。

1. 在 **[!UICONTROL User Notifications]** 類別中，選擇從此產品設定檔新增或移除使用者時，使用者是否會收到電子郵件通知。

1. 完成後，按一下 **[!UICONTROL Done]**。 現在已建立您的新產品設定檔。

   ![](../assets/do-not-localize/user_management_1.png)

1. 選取您的新產品設定檔，以開始管理權限。 在 **[!UICONTROL Users]** 索引標籤中，將使用者新增至您的產品設定檔。 如需關於此項目的詳細資訊，請參閱此[頁面](../about/access-management.md#assigning-product-profile)。

1. 執行上述所列的相同步驟，將 **[!UICONTROL Admin]** 新增至您的產品設定檔。

1. 從 **[!UICONTROL Permissions]** 索引標籤，選取兩個類別（**[!UICONTROL Sandbox]** 或 **[!UICONTROL Authoring]**）之一，以開啟 **[!UICONTROL Edit Permissions]** 頁面並為產品設定檔新增或移除權限。

   ![](../assets/do-not-localize/user_management_7.png)

1. 在 **[!UICONTROL Sandboxes]** 權限類別中，選擇要指派給產品設定檔的沙箱。 在 **[!UICONTROL Available Permissions Items]** 下方，按一下加號 (+) 圖示，將沙箱指派給您的輪廓。 如需沙箱的詳細資訊，請參閱本[區段](../about/access-management.md#sandboxes)。

   ![](../assets/do-not-localize/user_management_8.png)

1. 如有需要，請在 **[!UICONTROL Included Permission Items]**&#x200B;下方，按一下旁邊的 X 圖示，以移除產品設定檔的權限。

   ![](../assets/do-not-localize/user_management_9.png)

1. 在 **[!UICONTROL Authoring]** 權限類別中，執行與上述步驟相同的步驟，將權限新增至產品設定檔。
   <br>如需權限相關資訊，以及權限和 [!DNL Journey Orchestration] 不同功能之間的相容性，請參閱此[區段](../about/access-management.md#about-access-management)。

   ![](../assets/do-not-localize/user_management_10.png)

1. 完成後，按一下 **[!UICONTROL Save]**。

現在已建立並設定您的產品設定檔。 連結至此輪廓的使用者現在可以連線至 [!DNL Journey Orchestration]。

## 指派產品設定檔 {#assigning-product-profile}

已將產品設定檔指派給一組使用者，這些使用者在您的組織中會共用相同的權限。
您可在本區段中找到每個具備指派權限的現成可用產品設定檔清單。

若要指派可供使用者存取 [!DNL Journey Orchestration] 的產品設定檔：

1. 在 Admin Console 中，選取 **[!UICONTROL Journey Orchestration]**。

   ![](../assets/do-not-localize/user_management.png)

1. 選擇新使用者將與其連結的產品設定檔。

   ![](../assets/do-not-localize/user_management_2.png)

1. 按一下「**[!UICONTROL Add user]**」。

   您也可以將新使用者新增至使用者群組，以便微調一組共用的權限。 如需關於此項目的詳細資訊，請參閱此[頁面](https://helpx.adobe.com/tw/enterprise/using/user-groups.html)。

   ![](../assets/do-not-localize/user_management_3.png)

1. 輸入新使用者的電子郵件地址，然後按一下&#x200B;**[!UICONTROL Save]**。

   ![](../assets/do-not-localize/user_management_4.png)

之後，您的使用者應會收到一封電子郵件，而會將重新導向至 [!DNL Journey Orchestration] 執行個體。

## 使用 sandbox {#sandboxes}

[!DNL Journey Orchestration] 可讓您將執行個體分割到名為沙箱的個別虛擬環境中。
會透過Admin Console中的產品設定檔指派沙箱。 如需如何指派沙箱的詳細資訊，請參閱本[區段](../about/access-management.md#create-product-profile)。

[!DNL Journey Orchestration] 會反映針對指定組織建立的 Adobe Experience Platform 沙箱。
可從 Adobe Experience Platform 執行個體建立或重設 Adobe Experience Platform sandbox。 請參閱[沙箱使用者指南](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/user-guide.html?lang=zh-Hant)以取得詳細步驟。

您可在螢幕左上方找到沙箱切換器控制項。 若要從一個沙箱切換至另一個沙箱，請按一下切換器中目前作用中的沙箱，然後從下拉式清單中選取另一個沙箱。
