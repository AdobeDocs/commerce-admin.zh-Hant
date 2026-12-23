---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: 檢閱Commerce管理員的[!UICONTROL Customers] &gt； [!UICONTROL Wish List]頁面上的組態設定。
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>希望清單可讓註冊客戶建立他們未來要購買的產品系列。 客戶之間可以共用願望清單。

## [!UICONTROL General Options]

![一般選項](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 欄位 | [領域](../../getting-started/websites-stores-views.md#scope-settings) | 說明 |
|--- |--- |--- |
| [!UICONTROL Enabled] | 存放區檢視 | 為您的存放區啟用希望清單模組。 選項： `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | 存放區檢視 | 指定側邊欄中希望清單的可見性。 <br/>選項： `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | 網站 | ![Adobe Commerce](../../assets/adobe-logo.svg) （僅限Adobe Commerce as a Cloud Service）決定購物者是否可將無庫存產品加入願望清單。 此設定只會影響願望清單行為。 這不會變更目錄可見性或產品銷售性。 選項： `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | 存放區檢視 | ![Adobe Commerce](../../assets/adobe-logo.svg) （僅限Adobe Commerce）設為`Yes`時，可讓客戶建立及維護多個願望清單。 選項： `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | 存放區檢視 | ![Adobe Commerce](../../assets/adobe-logo.svg) （僅限Adobe Commerce）如果已啟用多個希望清單，可決定客戶可與其帳戶關聯的希望清單數量上限。 |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![共用選項](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 欄位 | [領域](../../getting-started/websites-stores-views.md#scope-settings) | 說明 |
|--- |--- |--- |
| [!UICONTROL Email Sender] | 存放區檢視 | 決定當共用願望清單時，要以傳送者身分顯示的商店連絡人。 預設連絡人： `General Contact` |
| [!UICONTROL Email Template] | 存放區檢視 | 決定共用希望清單時用於傳送之訊息的電子郵件範本。 預設範本： `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | 存放區檢視 | 決定批次可以傳送的最大電子郵件數量。 設定最大限制有助於減少伺服器的負載。 允許的最大數量為10,000。 預設值： `10` |
| [!UICONTROL Email Text Length Limit] | 存放區檢視 | 決定訊息中可包含的最大字元數。 允許的最大數量為10,000。 預設值： `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![我的願望清單連結](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 欄位 | [領域](../../getting-started/websites-stores-views.md#scope-settings) | 說明 |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | 網站 | 設定客戶帳戶儀表板中「希望清單摘要」的顯示。 選項： `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
