---
title: 安全性掃描
description: 瞭解如何執行增強式安全性掃描，並監控每個Adobe Commerce和Magento Open Source網站。
exl-id: 87d4739f-496c-4e47-89a3-70d3969c0fdb
role: Admin
feature: Security, Site Management, Reporting
TQID: 'https://experienceleague.adobe.com/htuqRHD-ZLrN42IPAdZrEzbea8UirA0xS9eMcksZNQs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 938d2364-5176-55ec-80f1-9415253e5e51
    internal-label: Site Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 99c63c81b0c8211bb765e4da970f71fc31df7713
workflow-type: tm+mt
source-wordcount: '1263'
ht-degree: 0%
---
# 安全性掃描

監視您的Adobe Commerce和Magento Open Source網站是否有安全性風險和惡意程式，並接收安全性更新和通知。

- 讓insight瞭解存放區的即時安全性狀態。
- 根據最佳實務接收建議，以協助解決問題。
- 排程每週、每日或依需求執行安全性掃描。
- 執行超過21,000項安全性測試，協助識別潛在的惡意軟體。
- 存取追蹤及監控網站進度的歷史安全性報告。
- 存取顯示成功和失敗檢查的掃描報告，並附上任何建議的動作。

安全性掃描工具可從[Commerce/Magento帳戶](../getting-started/commerce-account-create.md)的儀表板中免費取得。 如需技術資訊，請參閱&#x200B;_雲端基礎結構上的Commerce指南_&#x200B;中的[設定安全性掃描工具](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/launch/overview#set-up-the-security-scan-tool)。

![安全性掃描工具](./assets/magento-security-scan.png){width="600" zoomable="yes"}

## 工作流程

若要為您的Adobe Commerce或Magento Open Source網站設定安全性掃描工具，請完成兩個步驟：

1. [設定您的網站以進行安全性掃描](#step-1-set-up-your-site-for-security-scanning)
2. [設定自動安全性掃描](#step-2-configure-automatic-security-scans)

### 步驟1：設定您的網站以進行安全性掃描

1. 從Commerce首頁，登入您的[Commerce/Magento帳戶](../getting-started/commerce-account-create.md)。

2. 檢閱並接受使用安全性掃描工具的條款。

   1. 在左側面板中選擇&#x200B;**[!UICONTROL Security Scan]**。
   1. 按一下&#x200B;**[!UICONTROL Go to Security Scan]**。
   1. 讀取&#x200B;**[!UICONTROL Terms and Conditions]**。
   1. 按一下&#x200B;**[!UICONTROL Agree]**&#x200B;以繼續。

3. 在&#x200B;_[!UICONTROL Monitored Websites]_&#x200B;頁面上，按一下&#x200B;**[!UICONTROL +Add Site]**。

   如果您有多個網站具有不同的網域，請為每個網域設定個別的掃描。

   ![監視的網站](./assets/monitored-website.png){width="600" zoomable="yes"}

4. 產生確認代碼並新增至安全性掃描工具，以驗證您對網站網域的所有權。

   新增確認代碼的程式因您使用的店面型別而異。 請依照店面型別的步驟操作。

>[!BEGINTABS]

>[!TAB Commerce店面]

1. 輸入&#x200B;**[!UICONTROL Site URL]**&#x200B;和&#x200B;**[!UICONTROL Site Name]**。
1. 按一下&#x200B;**[!UICONTROL Generate Confirmation Code]**。
1. 按一下&#x200B;**複製**，將確認代碼複製到剪貼簿。

   ![產生確認代碼](./assets/scan-site1.png){width="400" zoomable="yes"}

1. 以具有完整管理員許可權的使用者身分登入您商店的管理員，並執行下列動作：

   1. 在&#x200B;_管理員_&#x200B;側邊欄中，移至&#x200B;**[!UICONTROL Content]** > _[!UICONTROL Design]_>**[!UICONTROL Configuration]**。
   1. 在清單中尋找您的網站，然後按一下&#x200B;**[!UICONTROL Edit]**。
   1. 展開&#x200B;**[!UICONTROL HTML Head]**&#x200B;區段的![擴充選擇器](../assets/icon-display-expand.png)。
   1. 向下捲動至&#x200B;**[!UICONTROL Scripts and Style Sheets]**，然後按一下任何現有程式碼結尾的文字方塊。 將確認代碼貼入文字方塊。

      ![指令碼和樣式表](./assets/scan-paste-code.png){width="600" zoomable="yes"}

   1. 完成時，按一下&#x200B;**[!UICONTROL Save Configuration]**。

1. 返回Commerce帳戶中的&#x200B;_[!UICONTROL Security Scan]_&#x200B;頁面，然後按一下&#x200B;**[!UICONTROL Verify Confirmation Code]**&#x200B;以建立網域的所有權。

>[!TAB PWA店面]

1. 輸入&#x200B;**[!UICONTROL Site URL]**&#x200B;和&#x200B;**[!UICONTROL Site Name]**。

1. 針對&#x200B;**[!UICONTROL Confirmation Code]**，請選擇`META Tag`選項，然後按一下&#x200B;**[!UICONTROL Generate Code]**。

1. 按一下&#x200B;**[!UICONTROL Copy]**&#x200B;以將產生的確認代碼META標籤複製到剪貼簿。

   ![產生確認代碼](./assets/scan-site2.png){width="400" zoomable="yes"}

1. 前往PWA Studio storefront專案目錄，並執行下列動作：

   1. 在PWA Studio專案目錄下，移至`packages > venia-concept > template.html`。
   1. 將複製的確認代碼（產生的META標籤）新增至HTML標題並儲存變更。

      ![複製確認代碼](./assets/code-pwa.png){width="600" zoomable="yes"}

   1. 返回PWA Studio CLI，使用Wyar安裝專案相依性並執行專案建置命令。

      ```sh
      yarn install &&
      yarn build
      ```

   1. *在您的雲端專案*&#x200B;中，建立`pwa`資料夾，並將內容複製到店面專案的`dist`資料夾中。

      ```sh
      mkdir pwa && cp -r <path to your storefront project>/dist/* pwa
      ```

   1. 使用Git CLI工具來暫存、提交這些變更，並將其推播至您的雲端專案。

      ```sh
      git add . &&
      git commit -m "Added storefront file bundles" &&
      git push origin
      ```

      建置流程完成後，變更將會部署至您的PWA店面。

1. 返回Commerce帳戶中的&#x200B;_[!UICONTROL Security Scan]_&#x200B;頁面，然後按一下&#x200B;**[!UICONTROL Verify Confirmation Code]**&#x200B;以建立網域的所有權。

>[!TAB AEM店面]

1. 輸入&#x200B;**[!UICONTROL Site URL]**&#x200B;和&#x200B;**[!UICONTROL Site Name]**。

1. 針對&#x200B;**[!UICONTROL Confirmation Code]**，請選擇`HTML Content`或`META Tag`選項，然後按一下&#x200B;**[!UICONTROL Generate Code]**。

1. 按一下&#x200B;**[!UICONTROL Copy]**&#x200B;將產生的確認代碼複製到剪貼簿。

   ![產生確認代碼](./assets/scan-site3.png){width="400" zoomable="yes"}

1. 前往AEM storefront專案目錄，並執行下列動作：

   1. 在AEM storefront專案目錄下，移至`head.html`。
   1. 將複製的確認代碼（產生的HTML內容或META標籤）新增至`head.html`檔案並儲存變更。

   >[!NOTE]
   >
   >只有在AEM店面專案目錄中的`head.html`檔案直接新增確認時，網站擁有權的驗證才能運作。 無法透過網頁編輯工具（如檔案製作或通用編輯器）新增它。

   ![複製確認代碼](./assets/code-aem.png){width="600" zoomable="yes"}

1. 使用Git CLI工具來暫存、認可這些變更，並將其推播至您的專案存放庫。

   ```sh
   git add . &&
   git commit -m "Added security scan confirmation code" &&
   git push origin
   ```

   建置流程完成後，變更將會部署至您的AEM商店前面。

1. 返回Commerce帳戶中的&#x200B;_[!UICONTROL Security Scan]_&#x200B;頁面，然後按一下&#x200B;**[!UICONTROL Verify Confirmation Code]**&#x200B;以建立網域的所有權。

>[!ENDTABS]

### 步驟2：設定自動安全性掃描

1. 成功驗證網站擁有權後，請為下列其中一種型別設定&#x200B;**[!UICONTROL Set Automatic Security Scan]**&#x200B;選項：

   **每週掃描（建議）**：

   選擇每週要執行掃描的&#x200B;**[!UICONTROL Week Day]**、**[!UICONTROL Time]**&#x200B;和&#x200B;**[!UICONTROL Time Zone]**。

   根據預設，掃描會排程每週的星期六午夜(UTC)開始，並持續到星期日凌晨。

   ![每週掃描](./assets/scan-weekly.png){width="500" zoomable="yes"}

   **每日掃描**：

   選擇每天要執行掃描的&#x200B;**[!UICONTROL Time]**&#x200B;和&#x200B;**[!UICONTROL Time Zone]**。

   根據預設，掃描會排程在每天的午夜UTC開始。

   ![每日掃描](./assets/scan-daily.png){width="500" zoomable="yes"}

1. 輸入您想要接收已完成掃描和安全更新通知的&#x200B;**[!UICONTROL Email Address]**。

>
>
>只有設定網站掃描的帳戶才能在[安全性掃描器表板](https://account.magento.com/scanner/websites/grid/)中檢視其報告。 其他使用者可以設定自己的掃描，以線上上檢視報告。 若要透過電子郵件共用掃描報告，請在設定自動掃描時，於&#x200B;**[!UICONTROL Receive report notifications and security updates at]**&#x200B;欄位中指定收件者。

    ！[電子郵件地址](./assets/scan-notification-email.png){width=&quot;400&quot; zoomable=&quot;yes&quot;}

1. 完成時，按一下&#x200B;**[!UICONTROL Submit]**。

   在驗證網域的所有權後，網站會顯示在您的Commerce帳戶的「受監控網站」清單中。

1. 如果您有多個網站具有不同的網域，請重複此程式，為每個網站設定安全性掃描。

## 管理掃描失敗

安全掃描工具可讓您直接從報表檢視管理掃描失敗。 您可以將特定的掃描失敗標示為誤判，並將它們從風險分數中排除。

### 管理掃描失敗的好處

管理掃描失敗有助於您透過以下方式維護更精確的存放區安全性概觀：

- 減少安全性報表中的誤判。
- 著重於需要注意的相關安全性問題。
- 維持更清楚的檢視畫面來瞭解商店的真實安全性狀態。
- 消除需聯絡支援人員以得知已知誤判的情況。
- 自行管理您已調查的掃描失敗以節省時間。

您可能想要將掃描失敗標示為誤判的常見情況包括：

- 當您已套用掃描工具未偵測到的安全性修補程式時。
- 當偵測到的問題不適用於您的特定商店設定時。
- 當您已實作可解決此問題的替代安全性措施時。
- 當掃描失敗是根據您刻意為業務需求設定的設定時。

### 忽略掃描失敗

若要管理已識別為誤判的掃描失敗，請遵循下列步驟：

1. 從&#x200B;_[!UICONTROL Monitored Websites]_&#x200B;頁面，按一下您要管理之網站的&#x200B;**[!UICONTROL View Report]**。

1. 在報表檢視中，找出要標籤為誤判的失敗掃描。

1. 按一下&#x200B;**[!UICONTROL Ignore]**&#x200B;以取得特定的掃描失敗。

   ![忽略掃描失敗](assets/security-scan-ignore-failure.png){width="600" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL Apply Changes]**&#x200B;儲存您的選擇。

略過的掃描失敗會移至&#x200B;_[!UICONTROL Ignored Results]_&#x200B;區段，並從您的風險分數中排除。

### 停止忽略掃描失敗

如果您需要將先前忽略的掃描失敗還原到使用中監視，請遵循下列步驟：

1. 在報表檢視中，捲動至&#x200B;_[!UICONTROL Ignored Results]_&#x200B;區段。

1. 按一下&#x200B;**[!UICONTROL Stop Ignoring]**&#x200B;以取得您要還原的掃描失敗。

   ![取消忽略掃描失敗](assets/security-scan-stop-ignoring-failure.png){width="600" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL Apply Changes]**&#x200B;儲存您的選擇。

掃描失敗會移回&#x200B;_[!UICONTROL Failed Scans]_&#x200B;區段，並包含在您的風險分數中。

### 檢視略過的掃描失敗

忽略的結果會出現在報表的個別區段中，而風險分數會自動更新，以僅反映作用中的掃描失敗。 您可以在套用變更之前選取多個專案，一次管理多個掃描失敗。

![檢視略過的掃描失敗](assets/security-scan-view-ignored-failures.png){width="600" zoomable="yes"}
