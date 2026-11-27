---
product: adobe campaign
title: inLastDays
description: 瞭解函式inLastDays
badge: label="舊版" type="Informative"
exl-id: 1fc29153-3554-4af1-bb2e-7bba53ffce69
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '45'
ht-degree: 22%
---
# inLastDays {#inLastDays}

如果指定的日期或日期時間介於現在與現在 — 差異天數之間，則傳回true。

## 類別

日期

## 函式語法

`inLastDays(<dateTime>,<delta>)`

## 參數

| 參數 | 類型 |
|-----------|------------------|
| 日期時間 | dateTime |
| delta | 整數 |

## 簽章與傳回型別

`inLastDays(<dateTime>,<integer>)`

傳回布林值。

## 範例

`inLastDays(toDateTime('2019-12-12T01:11:00Z'), 4)`

傳回true。
