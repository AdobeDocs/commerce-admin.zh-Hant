---
title: 建立及存取您的Commerce帳戶
description: 瞭解如何建立[!DNL Commerce]帳戶、使用Adobe ID登入、連結您的MAGE ID、重設密碼，以及與受信任的使用者共用帳戶存取權。
badgePaas: label="僅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# 建立並存取您的[!DNL Commerce]帳戶

對於部署在雲端基礎結構或內部部署的Adobe Commerce專案，[!DNL Commerce]帳戶是您管理Adobe Commerce服務的中央存取點。 從帳戶儀表板，您可以檢視訂閱、管理[!DNL Commerce]服務API金鑰、檢閱歷史帳單資訊，以及與組織中的其他使用者共同作業。

存取[!DNL Commerce]帳戶時涉及兩個識別碼：

- Adobe ID：您用來登入[!DNL Commerce]帳戶的登入。
- 影像識別碼： [!DNL Commerce]帳戶及其權益的識別碼。 帳戶建立並連結至您的Adobe ID時就會產生。

此主題可協助您：

- 建立[!DNL Commerce]帳戶、登入及重設密碼。
- 瞭解常見情況下[Adobe ID和MAGE ID案例](#adobe-id-and-mage-id-scenarios)。
- 瞭解[帳戶擁有權和授權](#account-ownership-and-licenses)如何影響您的存取權和支援權益，包括如何尋找您的[!DNL Commerce]組織。
- 共用您帳戶的存取權。

若要[提交您的第一個支援案例](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)或在特定店面之外管理您的Adobe Commerce關係，請先建立或存取您的[!DNL Commerce]帳戶。

在[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login)存取您的[!DNL Commerce]帳戶。 您可用的資訊和服務取決於帳戶擁有權、許可權和您組織的權益。

例如，只有[授權擁有者](#account-ownership-and-licenses)可以產生將[!DNL Commerce]服務連線至您的SaaS資料空間所需的[!DNL Commerce]服務API金鑰。 依預設，每個專案包含一個生產環境及兩個測試資料空間。 共用使用者無法代表授權擁有者產生金鑰。 授權擁有者可視需求與開發團隊共用金鑰。

以下熒幕擷圖顯示帳戶儀表板。

![您的[!DNL Commerce]帳戶](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>[!DNL Commerce]帳戶不再提供目前付費記錄的存取權。 [!UICONTROL Billing History]區段只會顯示在Adobe將帳單移至另一個系統之前建立的舊發票。 如需2024年12月之後發行的發票，請聯絡您的客戶成功案例經理(CSM)。 無法從[!DNL Commerce]帳戶頁面取得這些發票。

您的[!DNL Commerce]帳戶登入與商店管理員登入不同。 您通常會對每個系統使用不同的認證，而且每個系統的存取許可權都是獨立管理的。 若要使用Adobe ID登入商店管理員，請參閱&#x200B;[!DNL Commerce]*的* IMS整合指南中的[設定 [!DNL Commerce] 與Adobe ID的管理員整合](/help/getting-started/adobe-ims-config.md)。

## 建立[!DNL Commerce]帳戶 {#create-a-commerce-account}

任何人都可以建立免費的[!DNL Commerce]帳戶。 您使用的電子郵件地址只能與一個[!DNL Commerce]帳戶相關聯。

>[!NOTE]
>
>使用Adobe ID來建立和存取[!DNL Commerce]帳戶。
>
>如果您是新的授權擁有者，或自2022年8月起尚未登入的現有帳戶擁有者，您必須使用與您的MAGE ID相同的電子郵件地址來建立或使用Adobe ID登入。 您必須先將Adobe ID連結至您的MAGE ID，才能授予[共用存取權](#providing-shared-access-to-your-commerce-account)或產生[!DNL Commerce]服務API金鑰。 檢視[登入您的 [!DNL Commerce] 帳戶](#sign-in-to-your-commerce-account)。

1. 移至[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login/)。

1. 按一下&#x200B;**[!UICONTROL Sign in with Adobe ID]**。

1. 如果您沒有Adobe ID，請按一下&#x200B;**[!UICONTROL Create an account]**。 否則，請跳至最後一步。

   ![建立帳戶連結](./assets/account-create-link.png){width="700"}

1. 完成登錄檔單。

   ![帳戶資訊](./assets/account-create.png){width="700"}

1. 按一下&#x200B;**[!UICONTROL Create account]**。

1. 輸入傳送至您電子郵件地址的驗證碼。

   ![輸入驗證碼](./assets/verification-code.png){width="700"}

1. 建立及驗證您的Adobe ID後，請返回[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login)。

   系統會產生影像ID，並自動連結至您的Adobe ID。

>[!NOTE]
>
>建立帳戶之後，Adobe建議您為Adobe ID[&#128279;](https://helpx.adobe.com/tw/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html)設定兩步驟驗證。

## 登入您的[!DNL Commerce]帳戶 {#sign-in-to-your-commerce-account}

需要Adobe ID才能存取您的[!DNL Commerce]帳戶。 如果您屬於下列任一群組，則必須使用與MAGEID相同的電子郵件地址來連結Adobe ID：
- **新授權擁有者**：您的Commerce授權最近已布建MAGEID，而您尚未將其連結至Adobe ID。
- **舊版帳戶持有人**：您擁有舊版的MAGEID帳戶，而且自2022年8月起就沒有登入。

1. 移至[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login/)。

1. 按一下&#x200B;**[!UICONTROL Sign in with Adobe ID]**。

   ![使用Adobe登入畫面登入](./assets/sign-in-with-adobe.png){width="700"}

1. 輸入您的電子郵件地址，然後按一下&#x200B;**[!UICONTROL Continue]**。

1. 若要完成登入，請依照提示操作。

   您的[!DNL Commerce]帳戶儀表板隨即開啟。

## 重設密碼

重設Adobe ID的密碼。

1. 移至[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login/)。

1. 按一下&#x200B;**[!UICONTROL Sign in with Adobe ID]**。

1. 按一下&#x200B;**[!UICONTROL Get help signing in]**。

   ![取得協助登入](./assets/sign-in-get-help.png){width="700"}

1. 按一下&#x200B;**[!UICONTROL Reset your password]**。

   ![變更您的密碼](./assets/change-password.png){width="700"}

1. 輸入您的電子郵件地址。

1. 按一下&#x200B;**[!UICONTROL Continue]**。

   要完成重設，請按照提示操作。

## Adobe ID和影像ID案例 {#adobe-id-and-mage-id-scenarios}

傳統[!DNL Commerce]帳戶（也稱為Magento帳戶）是儲存您的MAGE ID及其許可權的帳戶。 您可以從[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login)進行管理，並使用連結至MAGE ID的Adobe ID登入。 它與您的雲端專案存取權不同。

下表顯示在每種情況下對您的Adobe ID和MAGE ID該怎麼做，以及之後的期望。

| 情境 | 發生什麼事 | Adobe ID該怎麼辦 | 影像ID / [!DNL Commerce]帳戶該做什麼 | 結果 |
| --- | --- | --- | --- | --- |
| Adobe和[!DNL Commerce]的新手 | 沒有Adobe ID，沒有影像ID | 登入[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login)期間出現提示時，請建立Adobe ID。 | 建立Adobe ID後，請重新登入。 | 已建立[!DNL Commerce]帳戶，且已產生影像ID並連結至Adobe ID |
| 有Adobe ID，但還沒有影像ID | 僅使用其他Adobe產品，或從未從[!DNL Commerce]帳戶登入頁面登入。 | 使用Adobe ID登入[Adobe Commerce帳戶](https://account.magento.com/customer/account/login)。 | 第一次成功登入會建立[!DNL Commerce]帳戶和影像ID | 影像ID會自動建立並連結 |
| 具有舊映像ID的舊版[!DNL Commerce]客戶 | 有歷史影像ID，但沒有Adobe ID | 使用與現有MAGE ID相同的電子郵件，在<https://account.adobe.com>建立Adobe ID | 使用&#x200B;**[!UICONTROL Sign in with Adobe ID]**&#x200B;登入[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login) | 現有影像ID已連結至新的Adobe ID |
| 帳戶轉移給新的擁有者或電子郵件地址 | 正確的路徑取決於目前擁有者和新擁有者是否已擁有Adobe ID和MAGE ID | 在[轉移Adobe Commerce帳戶](commerce-account-transfer.md)中識別您的轉移型別。 有些傳輸路徑會使用暫時性的電子郵件地址。 | Adobe ID電子郵件變更完成後，新的擁有者會提交支援請求，讓支援可以更新帳戶記錄。 | 新擁有者擁有[!DNL Commerce]帳戶。 雲端專案所有權不會變更。 |
| 僅使用雲端專案登入(accounts.magento.cloud) | 可以存取雲端專案，但無法存取傳統[!DNL Commerce]帳戶。 | 繼續針對雲端專案使用Adobe ID | 如果需要市集/授權，請使用相同的Adobe ID登入[[!DNL Commerce] 帳戶登入頁面](https://account.magento.com/customer/account/login)。 | 傳統[!DNL Commerce]帳戶和影像ID已建立並連結至Adobe ID。 雲端專案存取權會維持獨立。 若要連線您的accounts.magento.cloud和Magento.com登入，請參閱[連結Magento.com和accounts.magento.cloud帳戶登入](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins)。 |
| 具有新布建MAGEID的新授權擁有者 | 已為您的電子郵件地址建立新的[!DNL Commerce]授權和MAGEID，但您尚未登入或連結Adobe ID。 | 使用&#x200B;**[!UICONTROL Sign in with Adobe ID]**&#x200B;登入[Commerce帳戶登入頁面](https://account.magento.com)。 | 輸入與授權相符的電子郵件地址，或使用相同的電子郵件地址在account.adobe.com建立新的Adobe ID。 | 您的Adobe ID已連結至新布建的MAGEID，解除鎖定您的[!DNL Commerce]帳戶權益，並允許您授與共用存取權。 |

如果您想要[!DNL Commerce]個權益，但看不到MAGE ID，請使用使用這些權益相關電子郵件地址的Adobe ID登入[[!DNL Commerce] 帳戶](https://account.magento.com/customer/account/login)。 如果影像ID或權益仍沒有顯示，請聯絡支援或帳戶擁有者。

## 帳戶擁有權與授權 {#account-ownership-and-licenses}

帳戶擁有權與您的[!DNL Commerce]授權決定您可以對帳戶執行的操作，以及是否有可用的支援權益。

帳戶擁有者（也稱為授權擁有者）會管理典型的Commerce帳戶，以及與帳戶擁有者授權相關的企業責任。 帳戶擁有者可以授與共用存取權。

[!DNL Commerce]組織是Adobe Experience League支援中的實體，您的[!DNL Commerce]帳戶和支援權益已建立關聯。 當您提交或管理[!DNL Commerce]個支援案例時，請Select組織。

- 如果您不是帳戶擁有者，請[先建立您的 [!DNL Commerce] 帳戶](#create-a-commerce-account)，然後要求帳戶擁有者授與您共用存取權[&#128279;](#providing-shared-access-to-your-commerce-account)，這樣您才能有限地存取帳戶。
- 如果帳戶擁有者自2022年8月起尚未登入，則他們必須使用與其MAGE ID相同的電子郵件地址來建立Adobe ID。 使用者必須先將Adobe ID連結至MAGE ID，才能授與共用存取權。 檢視[登入您的 [!DNL Commerce] 帳戶](#sign-in-to-your-commerce-account)。
- 如果帳戶擁有者已離開公司、無法再存取該帳戶，或您需要將該帳戶轉寄到其他電子郵件地址，請使用[帳戶轉寄程式](commerce-account-transfer.md)將擁有權移至新的連絡人或電子郵件地址。
- 如果您在提交[支援案例](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)時找不到您的[!DNL Commerce]組織，請檢查下列專案：
  - 確認您選取正確的組織。
  - 確認您的帳戶擁有必要的支援權益。
  - 如果兩者都正確，請聯絡支援或帳戶擁有者，以調查您的帳戶與組織之間的關聯。
- 如果授權已過期，則在更新授權之前，將無法取得支援權益。
- 如果授權是根據新合約重新預約或轉移至其他組織，則新授權擁有者必須將其Adobe ID連結至與新授權相關聯的MAGE ID，並再次授與共用存取權。 來自上一個MAGE ID的共用存取不會自動延續。

  如果重新預約也建立了新的[!DNL Commerce]組織，則使用者必須在新組織下提交支援案例，因為先前的組織不再接受新案例。

## 共用您[!DNL Commerce]帳戶的存取權 {#providing-shared-access-to-your-commerce-account}

帳戶擁有者可以將共用存取權授予受信任的員工和服務供應商，以使用支援和帳戶相關功能，包括開啟和追蹤支援案例。 共用存取提供您[!DNL Commerce]帳戶的有限存取權。 它不會轉移所有權或授予Cloud Console專案存取權。

- 如果您不是帳戶擁有者，請在要求帳戶擁有者授與共用存取權之前[建立您的 [!DNL Commerce] 帳戶](#create-a-commerce-account)。

- 如果帳戶擁有者已離開公司或不再擁有帳戶的存取權，請使用[帳戶轉移程式](commerce-account-transfer.md)將擁有權移至新的連絡人。 帳戶擁有者會設定共用存取。 支援人員未進行設定。

>[!NOTE]
>
>共用使用者無法授與或轉移共用存取權給其他使用者。

如需詳細步驟，請參閱[共用 [!DNL Commerce] 帳戶](/help/getting-started/commerce-account-share.md)。

>[!MORELIKETHIS]
>
>- [共用 [!DNL Commerce] 帳戶](commerce-account-share.md) — 將有限存取權授與受信任的使用者
>- [轉移Adobe Commerce帳戶](commerce-account-transfer.md) — 將擁有權移至新的連絡人或電子郵件地址
>- [保護您的 [!DNL Commerce] 帳戶](commerce-account-secure.md) — 啟用雙因素驗證
>- [Adobe Commerce的Experience League支援使用手冊](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) — 提交和管理支援案例
