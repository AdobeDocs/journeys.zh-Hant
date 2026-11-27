---
product: adobe campaign
title: toDateOnly
description: 瞭解函式toDateOnly
badge: label="舊版" type="Informative"
exl-id: 2d7b132e-5ee0-4fa0-bacc-ce4c6ec7e794
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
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
