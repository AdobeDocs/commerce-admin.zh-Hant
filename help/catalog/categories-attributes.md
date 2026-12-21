---
title: 類別屬性
description: 在目錄中建立和管理類別屬性。
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# 類別屬性

>[!NOTE]
>
>此功能適用於&#x200B;**雲端上的Adobe Commerce或透過[[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/zh-hant/docs/commerce/aco-optimizer-connector/overview)與Adobe Commerce Optimizer整合的內部部署**。

類別屬性是用於描述目錄中的類別的其他欄位。 例如，您可以為類別子標題或摘要新增欄位。 存放區設定會定義當您設定類別時可用的屬性。

您可以將類別屬性定義為下列其中一種型別：

* `Text Field` — 用於輸入文字的單行欄位，例如副標題。
* `Text Area` — 用於輸入較長文字（例如摘要）的多行欄位。
* `Yes/No` — 具有預先定義`Yes`和`No`值的選取範圍
* `Date` — 用來選取或輸入日期的欄位，表示事件發生時間。

## 管理類別屬性

_[!UICONTROL Category Attributes]_&#x200B;頁面顯示類別可用的屬性。

![類別屬性格線](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

格線包含下列資訊：

| 欄 | 說明 |
|--- |--- |
| [!UICONTROL ID] | 指派給屬性的唯一識別碼。 |
| [!UICONTROL Attribute Code] | 用來識別屬性的內部名稱。 |
| [!UICONTROL Default Label] | 用來識別屬性的標籤。 |
| [!UICONTROL Data Type] | 屬性包含的資訊型別。 |

{style="table-layout:auto"}

使用[篩選控制項](../getting-started/admin-grid-controls.md)在格線中尋找類別屬性。 使用&#x200B;_[!UICONTROL Action]_&#x200B;欄中的&#x200B;**[!UICONTROL Select]**&#x200B;功能表管理屬性。

## 建立類別屬性

1. 在&#x200B;_管理員_&#x200B;側邊欄上，移至&#x200B;**[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**。

1. 按一下右上角的&#x200B;**[!UICONTROL Add New Attribute]**。

   ![類別屬性屬性](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. 針對&#x200B;**[!UICONTROL Default Label]**，輸入識別屬性的標籤。

1. 輸入唯一的&#x200B;**[!UICONTROL Attribute Code]**。

   屬性代碼必須使用小寫字母和數字，並允許使用底線。 程式碼必須以字母開頭，且不能包含空格。

1. 將&#x200B;**[!UICONTROL Data Type]**&#x200B;設定為屬性所包含的資訊型別。

   | 資料型別 | 說明 |
   |--- |--- |
   | [!UICONTROL Text Field] | 用於輸入文字的單行欄位。 |
   | [!UICONTROL Text Area] | 用於輸入較長文字的多行欄位。 |
   | [!UICONTROL Yes/No] | 具有預先定義`Yes`和`No`值的選取專案。 |
   | [!UICONTROL Date] | 用於選取或輸入日期的欄位。 |

   {style="table-layout:auto"}

1. 按一下&#x200B;**[!UICONTROL Save]**。
