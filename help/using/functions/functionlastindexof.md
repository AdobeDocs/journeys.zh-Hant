---
product: adobe campaign
title: lastIndexOf
description: 瞭解函式lastIndexOf
badge: label="舊版" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: e82f3c45-e2f0-421a-be7e-c52e4badebbf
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
source-wordcount: '64'
ht-degree: 18%
---
# lastIndexOf {#lastIndexOf}

傳回第二個引數最後一次出現的位置（在第一個引數中）。 如果沒有相符專案，則傳回–1。

## 類別

字串

## 函式語法

`lastIndexOf(<parameters>)`

## 參數

| 參數 | 類型 |
|-----------|------------------|
| 字串 | 字串 |
| 指定值 | 字串 |

## 簽章與傳回的型別

`lastIndexOf(<string>,<string>)`

傳回整數。

## 範例

`lastIndexOf("Hello, "l")`

傳回3。

說明：

在「Hello」中，「l」的最後一次出現位於位置3。
