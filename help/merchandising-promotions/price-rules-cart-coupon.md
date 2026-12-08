---
title: 優惠券代碼
description: 瞭解如何將優惠券代碼與購物車價格規則搭配使用，以在符合一組條件時套用折扣。
exl-id: 4f2e6203-0de2-44eb-a5f7-edd7b5f714d1
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/axmELQfcYT3VH7GBKMh-Z3xdN1v6eROpIp9FDYb6zBg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fe1b5eaa3b540d86c6657616eaa7d16accb9116e
workflow-type: tm+mt
source-wordcount: '2736'
ht-degree: 0%
---
# 優惠券代碼

優惠券代碼與[購物車價格規則](price-rules-cart.md)搭配使用，以便在符合一組條件時套用折扣。 例如，您可為特定客戶群組或購買超過特定金額的任何人建立優惠券代碼。 若要將優惠券套用至購買，客戶可以在購物車中輸入優惠券代碼，或可能在&#x200B;_實體店_&#x200B;的收銀機中輸入優惠券代碼。 以下是一些可在商店中使用抵用券的方式：

- 以電子郵件傳送優惠券給客戶
- 產生列印的優惠券
- 為行動使用者建立店內優惠券

優惠券代碼可以透過電子郵件傳送，或納入電子報、目錄和廣告中。 優惠券代碼清單可匯出並傳送至商業印表機。 您也可以使用快速回應代碼來建立店內優惠券，讓購物者可以用智慧型手機掃描這些代碼。 QR碼可連結至網站上包含促銷活動詳細資訊的頁面。

自Commerce 2.4.7起，購物者可為購物車套用多張優惠券。 商戶也可以使用購物協助來套用多張優惠券。

>[!NOTE]
>
>具有相同優先順序的購物車價格規則不會產生合併折扣。 每個規則（抵用券）會根據資料庫中的購物車價格規則ID逐一套用至相符的產品。 為了控制套用折扣的順序，Adobe建議為每個新增的購物車價格規則設定不同的優先順序。

## 設定優惠券代碼

>[!BEGINSHADEBOX]

依預設，Commerce支援兩種建立優惠券代碼的方法：

1. 建立單一特定抵用券代碼
1. 正在產生多個&#x200B;_隨機_&#x200B;優惠券代碼

如果您已有您要匯入並與購物車價格規則產生關聯的優惠券代碼清單，您應考慮使用[Commerce Marketplace](https://marketplace.magento.com/)的擴充功能。

>[!ENDSHADEBOX]

自動產生的優惠券代碼的長度和格式由設定控制。 這些字元可以設定為所有數字、所有字母或組合。 您可以在設定的間隔處插入破折號，以方便閱讀，並新增首碼和尾碼以將程式碼與特定行銷活動或方案建立關聯。

1. 在&#x200B;_管理員_&#x200B;側邊欄上，移至&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。

1. 在左側面板中，展開&#x200B;**[!UICONTROL Customers]**&#x200B;並選擇&#x200B;**[!UICONTROL Promotions]**。

   ![客戶組態 — 自動產生特定優惠券代碼](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. 展開&#x200B;**[!UICONTROL Auto Generated Specific Coupon Codes]**&#x200B;區段。

   ![客戶組態 — 自動產生特定優惠券代碼](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. 輸入&#x200B;**[!UICONTROL Code Length]**，包括首碼、尾碼和分隔符號。

1. 將&#x200B;**[!UICONTROL Code Format]**&#x200B;設定為下列其中一項：

   - `Alphanumeric`
   - `Alphabetical`
   - `Numeric`

1. 針對&#x200B;**[!UICONTROL Code Prefix]**，輸入您要出現在所有優惠券代碼開頭的值。

1. 針對&#x200B;**[!UICONTROL Code Suffix]**，輸入您要出現在所有優惠券代碼結尾的值。

1. 針對&#x200B;**[!UICONTROL Dash Every X Characters]**，輸入每個破折號之間的字元數。

   即使數字相同，使用不同破折號模式的抵用券代碼也會被視為不同的代碼。

1. 完成時，按一下&#x200B;**[!UICONTROL Save Config]**。

## 建立優惠券

>[!NOTE]
>
>[!BADGE 僅限PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}在您建立優惠券之前，請使用`bin/magento cron:run`命令確認cron正在執行。 如需詳細資訊，請參閱&#x200B;_組態指南_&#x200B;中命令列[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#run-cron-from-the-command-line)的執行cron。

### 方法1：建立特定抵用券

1. 依照指示建立[購物車價格規則](price-rules-cart.md)。

1. 在&#x200B;**[!UICONTROL Rule Information]**&#x200B;區段中，將&#x200B;**[!UICONTROL Coupon]**&#x200B;設為`Specific Coupon`。

1. 輸入要用於促銷活動的&#x200B;**[!UICONTROL Coupon Code]**。

   程式碼的格式（數字、英數字元或字母順序）由[組態](#configure-coupon-codes)決定。

1. 若要限制抵用券的使用次數，請執行下列動作：

   - 輸入&#x200B;**[!UICONTROL Uses per Coupon]**&#x200B;的數字。
   - 輸入&#x200B;**[!UICONTROL Uses per Customer]**&#x200B;的數字。

   如需無限制使用，請將這些欄位留空。

   ![購物車價格規則 — 優惠券資訊](./assets/coupon-info.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >如果多個客戶同時使用相同的優惠券，則由於優惠券處理延遲，可能會超過設定的使用量限制。

1. 若要讓抵用券在某個時段內有效，請執行下列步驟：

   - ![Magento Open Source](../assets/open-source.svg) （僅限Magento Open Source）完成&#x200B;**從**&#x200B;到&#x200B;**的**&#x200B;日期。 若要選取日期，請按一下每個欄位旁的&#x200B;**行事曆** （![行事曆圖示](../assets/icon-calendar.png)）圖示。 如果您將日期範圍保留為空白，則規則不會過期。

   - ![Adobe Commerce](../assets/adobe-logo.svg) （僅限Adobe Commerce）執行下列任一項作業：

     **選項1：**&#x200B;排程新的更新

     - 按一下頁面右上角的&#x200B;**[!UICONTROL Schedule New Update]**。

       ![排程更新](./assets/coupon-schedule-new-update.png){width="600" zoomable="yes"}

     - 輸入&#x200B;**[!UICONTROL Update Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**。

     - 從行事曆（ ![行事曆圖示](../assets/icon-calendar.png) ）選擇&#x200B;**開始日期**&#x200B;和&#x200B;**[!UICONTROL End Date]**。 如果您將日期範圍保留為空白，則規則不會過期。

     - 完成時，按一下&#x200B;**[!UICONTROL Save]**。

       ![購物車價格規則 — 排程變更](./assets/coupon-scheduled-change.png){width="600" zoomable="yes"}

     **選項2：**&#x200B;指派給現有的更新：

     - Select **[!UICONTROL Assign to Another Update]**。

     - 在清單中找到更新，然後按一下&#x200B;**[!UICONTROL Select]**。

1. 視需要完成[購物車價格規則](price-rules-cart.md)。

### 方法2：產生優惠券批次

產生折扣券是非同步操作，會在背景執行，因此您可以繼續在Admin中工作，而不需要等候操作完成。 當工作完成時，系統會顯示訊息。

1. 依照指示建立[購物車價格規則](price-rules-cart.md)。

1. 在&#x200B;**[!UICONTROL Coupon Code]**&#x200B;底下，選取&#x200B;**[!UICONTROL Use Auto Generation]**&#x200B;核取方塊。

1. 若要限制每位客戶可使用抵用券的次數，請輸入&#x200B;**[!UICONTROL Uses per Customer]**&#x200B;的數量。

   ![購物車價格規則 — 產生自動編號的優惠券](./assets/coupon-auto.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >如果多個客戶同時使用相同的優惠券，則由於優惠券處理延遲，可能會超過設定的使用量限制。

1. 向下捲動並展開![擴充選擇器](../assets/icon-display-expand.png) **[!UICONTROL Manage Coupon Codes]**&#x200B;區段，然後執行下列動作：

   ![購物車價格規則 — 管理優惠券代碼](./assets/manage-coupon-codes.png){width="600" zoomable="yes"}

   - 針對&#x200B;**[!UICONTROL Coupons Qty]**，輸入您要產生的抵用券數目。

   - 輸入&#x200B;**[!UICONTROL Code Length]**，不包含前置詞、尾碼或分隔符號。

   - 將&#x200B;**[!UICONTROL Code Format]**&#x200B;設定為下列其中一項：

     - `Alphanumeric`
     - `Alphabetical`
     - `Numeric`

   - （選用）輸入要新增至程式碼開頭的&#x200B;**[!UICONTROL Code Prefix]**。

   - （選用）輸入要新增至程式碼結尾的&#x200B;**[!UICONTROL Code Suffix]**。

   - （選用）對於&#x200B;**[!UICONTROL Dash Every X Characters]**，請輸入每個破折號之間的字元數。 例如，如果程式碼長度為12個字元，且每四個字元有一段破折號，則看起來會像`xxxx-xxxx-xxxx`。 破折號讓程式碼更容易閱讀和輸入。

1. 完成時，按一下&#x200B;**[!UICONTROL Generate]**。

   系統顯示`Message is added to queue, wait to get your coupons soon`。

   cron作業完成後，將顯示產生的代碼清單。

   | 欄位 | 說明 |
   |-------------|-------------|
   | [!UICONTROL Coupon Code] | 已建立且可用於接收特殊條件的唯一優惠券代碼。 |
   | [!UICONTROL Created] | 抵用券代碼的建立日期。 |
   | [!UICONTROL Used] | 表示是否已使用抵用券。 |
   | [!UICONTROL Times Used] | 表示使用抵用券代碼的次數。 |

   {style="table-layout:auto"}

您可以選取檔案格式並按一下&#x200B;**[!UICONTROL Export]**，將優惠券代碼匯出為CSV或Excel XML檔案。

若要刪除優惠券代碼，請從清單中選取一或多個代碼。 從&#x200B;**[!UICONTROL Actions]**&#x200B;選擇器中的Select `Delete`，然後按一下&#x200B;**[!UICONTROL Submit]**。

### 方法3：自訂抵用券代碼

僅[!BADGE SaaS]{type=Positive url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer專案（Adobe管理的SaaS基礎結構）。"}

建立[購物車價格規則](price-rules-cart.md)後，您可以手動將自訂優惠券代碼新增至規則。

1. 在&#x200B;_Admin_&#x200B;側邊欄上，前往&#x200B;**[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;並選取您要新增自訂優惠券代碼的規則。

1. 展開&#x200B;**[!UICONTROL Manage Coupon Codes]**&#x200B;區段，然後按一下&#x200B;**[!UICONTROL Add Custom Coupon]**。

   網格包含&#x200B;**[!UICONTROL Expiration]**&#x200B;欄，顯示每個優惠券在存放區時區的到期日。 您可以依此欄篩選及排序網格。

   ![自訂優惠券代碼](./assets/custom-coupon-codes.png){width="600" zoomable="yes"}

1. 在&#x200B;**[!UICONTROL Add Custom Coupon]**&#x200B;對話方塊中，輸入您要用於購物車價格規則的優惠券代碼。

1. （選擇性）如果規則已啟用&#x200B;**[!UICONTROL Use individual coupon expiration dates]**，請使用&#x200B;_行事曆_ （![行事曆圖示](../assets/icon-calendar.png)）為優惠券選擇&#x200B;**[!UICONTROL Expiration Date]**。 日期和時間在商店的時區內。 讓欄位留空以取得沒有到期日的優惠券。

1. 按一下&#x200B;**[!UICONTROL Save]**。

   ![新增優惠券代碼](./assets/add-custom-coupon.png){width="600" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL Save]**&#x200B;以更新購物車價格規則。

若要刪除自訂優惠券代碼，請在格線中選取要刪除的代碼，然後從&#x200B;**[!UICONTROL Actions]**&#x200B;選取器中選取&#x200B;**[!UICONTROL Delete]**。

若要編輯自訂優惠券代碼、變更其到期日或檢視使用詳細資料，請按一下&#x200B;**[!UICONTROL Actions]**&#x200B;欄中的&#x200B;**[!UICONTROL Edit]**。

<InlineAlert variant="info" slots="text"/>

無法編輯或刪除屬於購物車價格規則的主要優惠券代碼。

![編輯優惠券代碼](./assets/edit-coupon-code.png){width="600" zoomable="yes"}

當您匯出優惠券代碼時，檔案會包含`Expiration (UTC)`欄，每個優惠券的到期日為UTC。

#### 優惠券到期日

依預設，購物車價格規則的所有優惠券代碼會在規則的&#x200B;**[!UICONTROL To]**&#x200B;日期到期。 若要在不同時間結束個別自訂優惠券代碼（例如，結束時間早於社群媒體代碼的電子郵件促銷活動代碼），請在[規則設定](price-rules-cart-create.md#step-1-add-a-rule)中開啟&#x200B;**[!UICONTROL Use individual coupon expiration dates]**。 此選項適用於設定為`Specific Coupon`且已關閉&#x200B;**[!UICONTROL Use Auto Generation]**&#x200B;的&#x200B;**[!UICONTROL Coupon]**&#x200B;規則。

![使用個別優惠券到期日](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

開啟選項時：

- 每個自訂抵用券代碼會在到期日或規則的&#x200B;**[!UICONTROL To]**&#x200B;日期（以先到者為準）停止運作。 晚於規則&#x200B;**[!UICONTROL To]**&#x200B;日期的到期日無效。
- 沒有到期日的優惠券代碼遵循規則的&#x200B;**[!UICONTROL From]**&#x200B;和&#x200B;**[!UICONTROL To]**&#x200B;日期。
- 無法儲存過去的到期日期。
- 規則的主要優惠券代碼沒有自己的到期日。

停用此選項時，會儲存但不會強制使用抵用券到期日，而且所有抵用券代碼都會依循規則的日期。

#### 大量匯入自訂優惠券代碼

如果您有預先定義的優惠券代碼清單，可以從CSV檔案將它們附加至購物車價格規則，而不是分別新增每個代碼。 CSV檔案可以包含一欄和抵用券代碼，或包含每個代碼的選擇性到期日。

1. 在&#x200B;_管理員_&#x200B;側邊欄上，前往&#x200B;**[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;並選取您要將自訂優惠券代碼匯入其中的規則。

1. 展開&#x200B;**[!UICONTROL Manage Coupon Codes]**&#x200B;區段，然後按一下&#x200B;**[!UICONTROL Import]**。

   >[!NOTE]
   >
   >**[!UICONTROL Import]**&#x200B;按鈕可用於儲存的購物車價格規則，其中&#x200B;**[!UICONTROL Coupon]**&#x200B;設定為`Specific Coupon`且&#x200B;**[!UICONTROL Use Auto Generation]**&#x200B;已關閉。

1. 在&#x200B;**[!UICONTROL Import Coupons]**&#x200B;對話方塊中，按一下&#x200B;**[!UICONTROL Choose File]**&#x200B;並選取包含您要匯入的優惠券代碼的CSV檔案。

   CSV檔案必須符合下列要求：

   | 需求 | 值 |
   |-------------|-------|
   | 每個檔案的最大程式碼數 | 1,000 |
   | 檔案大小上限 | 512 KB |
   | 程式碼長度上限 | 每個程式碼255個字元 |
   | 重複程式碼 | 同一檔案內不允許 |

   {style="table-layout:auto"}

   若要設定到期日，請新增含有`code`欄和`expiration_date`欄的標題列。 包含多欄的檔案必須包含標題列。 會忽略其他欄。

   | 欄 | 說明 |
   |--------|-------------|
   | `code` | 必填。 優惠券代碼。 |
   | `expiration_date` | 選填。 到期日為UTC，格式為`YYYY-MM-DD`或`YYYY-MM-DD HH:MM:SS`。 沒有時間的日期將於當天結束時(`23:59:59` UTC)到期。 讓抵用券的值保持空白，不設其本身的到期日。 |

   {style="table-layout:auto"}

   範例：

   ```csv
   code,expiration_date
   NEWSLETTER10,2027-04-15
   INFLUENCER10,2027-04-30 18:00:00
   VIP10,
   ```

   >[!NOTE]
   >
   >到期日只有在規則啟用&#x200B;**[!UICONTROL Use individual coupon expiration dates]**&#x200B;時才會強制執行。 停用此選項時，日期會匯入但未強制執行，且匯入結果會顯示通知。
   >
   >日期在過去的列不會匯入，且會報告為無效。 日期格式無效的列也不會匯入。 已存在的程式碼會略過，而且不會更新其到期日期。

   選取檔案後，對話方塊會顯示&#x200B;**[!UICONTROL Preview]**，其中顯示準備匯入的程式碼數目，以及檔案中第一個程式碼的範例。

   ![匯入優惠券對話方塊](./assets/import-custom-coupons.png){width="600" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL Import]**。 此對話方塊會顯示已排入佇列的程式碼數目摘要，以及任何已略過的現有程式碼清單。

   ![匯入優惠券結果](./assets/import-coupons-result.png){width="600" zoomable="yes"}

若要監視匯入的進度和詳細結果，請按一下&#x200B;**[!UICONTROL View progress in Bulk Actions Log]**，或移至&#x200B;**[!UICONTROL System]** > _[!UICONTROL Action Log]_>**[!UICONTROL Bulk Actions]**。 每個匯入都會顯示為&#x200B;**[!UICONTROL Bulk Actions]**&#x200B;中的單一專案，並選取一個專案。

## 優惠券報告

_優惠券_&#x200B;報告彙總了特定日期範圍內使用的每個優惠券資料。 由於優惠券是從購物車套用的，因此報表包含所有已兌換優惠券的資料，不論[訂單狀態](../stores-purchase/order-status.md)為何。 因此，報表可能同時包含預計和實際總計。 您可針對特定商店檢視、時段、訂單狀態和購物車價格規則來篩選報表。

在下列範例中，兩個客戶使用了抵用券代碼「H20」。 其中一個訂單已開立商業發票，但另一個訂單仍為&#x200B;_擱置中_。 「預估銷售小計」、「銷售折扣」及「銷售總計」欄位會顯示這兩個訂單的彙總金額，但「小計」、「折扣」及「總計」欄位中只會顯示實際開立商業發票的訂單。 報表中的每一列代表單一優惠券促銷活動。

![優惠券報告](./assets/reports-coupons.png){width="600" zoomable="yes"}

### 執行報告

1. 在&#x200B;_管理員_&#x200B;側邊欄上，移至&#x200B;**[!UICONTROL Reports]** > _[!UICONTROL Sales]_>**[!UICONTROL Coupons]**。

1. 如果您有多個存放區檢視，請在左上角設定&#x200B;**[!DNL Store View]**&#x200B;以建立報告的範圍。

1. 若要重新整理當天的銷售[統計資料](../getting-started/sales-reports.md#refresh-statistics)，請按一下工作區頂端的&#x200B;_上次更新時間_&#x200B;訊息。

   接著，按一下以選取&#x200B;**[!UICONTROL Coupons]**&#x200B;核取方塊，然後按一下&#x200B;**[!UICONTROL Refresh]**。

   ![優惠券報告 — 重新整理統計資料](./assets/reports-coupons-refresh-statistics.png){width="600" zoomable="yes"}

1. 若要篩選資料，請執行下列動作：

   ![優惠券報告 — 篩選器](./assets/reports-coupons-filters.png){width="600" zoomable="yes"}

   - 將&#x200B;**[!UICONTROL Date Used]**&#x200B;設定為下列其中一項：

     - `Order Created`
     - `Order Updated`

     _已更新訂單_&#x200B;報告是即時建立的，不需要重新整理。

   - 若要定義報告所涵蓋的時間期間，請將&#x200B;**[!UICONTROL Period]**&#x200B;設為下列其中一項：

     - `Day`
     - `Month`
     - `Year`

   - 若要定義報表的日期範圍，請以M/D/YY格式輸入&#x200B;**起始**&#x200B;和&#x200B;**起始**&#x200B;日期。

   - 若要列印特定[訂單狀態](../stores-purchase/order-status.md)的報告，請將&#x200B;**[!UICONTROL Order Status]**&#x200B;設為`Specified`並從清單中選擇訂單狀態。

   - 若要忽略報表中沒有資料的列，請將&#x200B;**[!UICONTROL Empty Rows]**&#x200B;設為`No`。

   - 若要定義報表中包含的抵用券活動，請執行下列任一項作業：

     - 若要納入所有價格規則的所有優惠券活動，請將&#x200B;**[!UICONTROL Cart Price Rule]**&#x200B;設為`Any`。
     - 若要僅包含與特定價格規則相關的活動，請將&#x200B;**[!UICONTROL Cart Price Rule]**&#x200B;設為`Specified`並在清單中選取購物車價格規則。

1. 準備執行報告時，請按一下&#x200B;**[!UICONTROL Show Report]**。

   報表會顯示在頁面底部。

### 篩選器選項

| 欄位 | 說明 |
|--- |--- |
| [!UICONTROL Date Used] | 識別當作報表基礎的日期欄位。 選項：<br/>**[!UICONTROL Order Created]**：根據客戶下訂單的日期產生報表。 若要確保包含最新的資料，請按一下訊息中的連結，重新整理統計資料。<br/>**[!UICONTROL Order Updated]**：根據上次更新訂單的日期產生報表。 此報告使用即時資料，不需要重新整理統計資料。 |
| [!UICONTROL Period] | 決定用於報表的日期範圍型別。 選項： `Day` / `Month` / `Year` |
| [!UICONTROL From] | 表示報表所包含訂單資料範圍內的第一個日期。 |
| [!UICONTROL To] | 表示報表所包含訂單資料範圍中的最後日期。 |
| [!UICONTROL Order Status] | 依訂單狀態篩選報表。 報表可針對所有訂單產生，或可限製為特定訂單狀態。 選項： <br/>**[!UICONTROL Any]**：包含所有訂單，無論狀態為何。<br/>**[!UICONTROL Specified]**：僅包含具有指定狀態的訂單。 報表中不包含已取消的訂單。 |
| [!UICONTROL Empty Rows] | 決定報表是否包含可擷取的任何空白資料列。 選項： `Yes` / `No` |
| [!UICONTROL Cart Price Rules] | 決定報表要包含哪些優惠券促銷活動。 選項： <br/>**[!UICONTROL Any]**：包含在指定日期範圍內使用的任何優惠券促銷的訂單資訊。<br/>**[!UICONTROL Specified]**：僅包含在指定日期範圍內所選優惠券促銷的訂單資訊。 |

{style="table-layout:auto"}

### 報表欄

| 欄 | 說明 |
|--- |--- |
| [!UICONTROL Interval] | 表示報表中要包含的優惠券使用日期範圍。 間隔可以是特定的日、月、年或日期範圍。 間隔日期的格式如下列範例所示，根據&#x200B;**[!UICONTROL Period]**&#x200B;設定中設定的值： <br/>`Day`： 6/21/19<br/>`Month`： 6/2019<br/>`Year`： 2019 |
| [!UICONTROL Coupon Code] | 客戶在購物車中輸入折扣代碼以取得折扣。 |
| [!UICONTROL Price Rule] | 與抵用券相關聯的價格規則名稱。 |
| [!UICONTROL Uses] | 在報表指定的日期範圍內使用抵用券的次數。 |
| [!UICONTROL Sales Subtotal] | 所有與抵用券一起下訂單的預計小計。 <br/>銷售小計代表所有合格訂單的彙總小計，並包含`Pending`個尚未開立商業發票的銷售訂單。 |
| [!UICONTROL Sales Discount] | 所有與優惠券一起下訂單的預計折扣金額。 <br/>折扣代表所有合格訂單的彙總折扣金額，並包含`Pending`個尚未開立商業發票的銷售訂單。 |
| [!UICONTROL Sales Total] | 所有與優惠券一起下單的訂單的預計總計。 「銷售總額」包含任何運費和手續費，減去折扣金額。 <br/>銷售總計代表所有合格訂單的彙總總金額，並包含`Pending`個尚未開立商業發票的銷售訂單。 值包括「小計」加上「送貨與處理」，再減去「折扣」加上「稅捐」。<br/> 計算者： `((Subtotal + Shipping & Handling) - Discount) + Tax` |
| [!UICONTROL Subtotal] | 使用抵用券之所有已開立商業發票訂單的彙總小計。 |
| [!UICONTROL Discount] | 使用抵用券之所有已開立商業發票訂單的彙總折扣。 |
| [!UICONTROL Total] | 使用抵用券之所有已開立商業發票訂單的彙總訂單總計。 |

{style="table-layout:auto"}
