---
product: adobe campaign
title: toDateOnly
description: 瞭解函式toDateOnly
badge: label="舊版" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 2d7b132e-5ee0-4fa0-bacc-ce4c6ec7e794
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
source-wordcount: '59'
ht-degree: 20%
---
# toDateOnly{#toDateOnly}

將引數值轉換為僅日期值。

## 類別

轉換

## 函式語法

`toDateOnly(<parameters>)`

## 參數

| 參數 | 類型 |
|-----------|------------------|
| ISO-8601或&quot;YYYY-MM-DD&quot;格式的日期（XDM日期格式） | 字串 |
| 日期 | 日期 |

## 簽章與傳回的型別

`toDateOnly(<date>)`

`toDateOnly(<string>)`

傳回日期時間而不考慮時區。

## 範例

`toDateOnly("2016-08-18")`

傳回代表2016-08-18的dateOnly物件。
