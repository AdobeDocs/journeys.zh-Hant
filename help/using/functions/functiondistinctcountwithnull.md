---
product: adobe campaign
title: distinctCountWithNull
description: 瞭解函式distinctCountWithNull
badge: label="舊版" type="Informative"
exl-id: b8380d30-160e-45c2-b187-34eb42845923
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '51'
ht-degree: 33%
---
# distinctCountWithNull {#distinctCountWithNull}

計算不同值的數量，包括null值。

## 類別

彙總

## 函式語法

`distinctCountWithNull(<listAny>)`

## 參數

| 參數 | 類型 |
|-----------|------------------|
| 清單 | listString |
| 清單 | listBoolean |
| 清單 | listInteger |
| 清單 | listDecimal |
| 清單 | listDuration |
| 清單 | listDateTime |
| 清單 | listDateTimeOnly |
| 清單 | listDateOnly |

## 簽章與傳回的型別

`distinctCountWithNull(<listAny>)`

傳回整數。

## 範例

`distinctCountWithNull([10,2,10,null])`

傳回3。
