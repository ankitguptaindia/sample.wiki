### Verification of the Option to Enable Enhanced Conversions on the Onboarding Screen When Merchant Has Already Accepted Terms of Service

**Objective:** To verify the functionality of the option to enable Enhanced Conversions on the onboarding screen when the merchant has already accepted the Terms of Service.

**Steps:**

1. Complete the onboarding steps from 1 to 3.
2. Fill out all required details on step 4 and click on 'create a paid campaign'. 

**Expected Results:**

1. A pop-up modal should appear with the message "You’ve successfully set up Google Listings & Ads!"
2. Pagination icons should be visible with two pages.
3. The 'Next' button should appear in the bottom right corner of the pop-up modal.
4. After clicking on the 'Next' button, the next page should open with the message "Optimize your conversion tracking with Enhanced Conversions" and body text.
5. Buttons such as 'Confirm', 'Close', and 'Back' should be visible.
6. After clicking on the 'Confirm' button, a 'Status Successfully Set' message should appear. 

<Details>
<summary>Demo Video</summary>


https://github.com/ankitguptaindia/sample/assets/6384299/0d84c8b8-ff81-4049-87be-856cf251d045

</Details

 
----

### Verification of Enhanced Conversion Status in GL&A Setting After Enabling from the Onboarding Screen. 

**Objective:** To verify if the Enhanced Conversion setting is enabled after enabling it from the onboarding screen.

**Steps:**

1. Follow the previous Test Case to enable Enhanced Conversion from the onboarding screen.
2. Navigate to WP Dashboard > Marketing > Google Listing & Ads > Settings.
3. Scroll down the page and locate the option 'Enhanced Conversion Tracking'.  

**Expected Result:**

The Enhanced Conversion Tracking setting should display a button with the status 'Disable'.

<Details>
<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/aaa637e0-d228-4f67-8160-e9358fb816e1

</Details>

***

### Verification of Enhanced Conversion Status in Global Site Tag

**Objective:** To ensure that the Enhanced Conversion Tracking status is correctly reflected in the Global Site Tag and that user data is appropriately encrypted on the order received page.

**Steps:** 

1. If the Enhanced Conversion setting is not already enabled, navigate to WP Dashboard > Marketing > Google Listing & Ads > Settings and enable it.
2. Add a product to the cart and proceed to complete the checkout process.
3. Verify that the order is successfully placed and the thank you page is displayed to the customer.
4. View the source code of the thank you page. 

**Expected Result:**

1. The configuration 'allow_enhanced_conversions:true' should be present in the Global Site Tag within the source code of the thank you page.
2. User data should be present in encrypted form on the thank you page. As shown in the screenshot. 

<Details>

<summary>Screenshot</summary>

| Enhanced Conversion Tracking Status | Source Code of Thank you page |
|--------|--------|
| ![Screenshot 2024-03-12 at 8 07 16 PM](https://github.com/woocommerce/google-listings-and-ads/assets/6384299/32e76e89-053c-4f2b-b080-846f401def3c) | ![Screenshot 2024-03-12 at 8 08 38 PM](https://github.com/woocommerce/google-listings-and-ads/assets/6384299/db9916f8-6aaa-4e09-b230-7625b4fefc0b) |
|  | ![Screenshot 2024-03-12 at 8 10 45 PM](https://github.com/woocommerce/google-listings-and-ads/assets/6384299/2fba00dc-2607-45c4-a160-c0761caf8024) | 

</Details>

<Details>
<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/64eed838-3011-432d-bd13-6982fbd20509

</Details>

***

###  Verification of Enhanced Conversion Status in Global Site Tag (When Setting is Disabled)

**Objective:** To verify that the Enhanced Conversion Tracking Config is not reflected in the Global Site Tag (gtag.js) and user data is not avaivle on the order received source page when the setting is disabled.

**Steps:**

1. Ensure that the Enhanced Conversion setting is disabled from WP Dashboard > Marketing > Google Listing & Ads > Settings.
2. Add a product to the cart and proceed to complete the checkout process.
3. Verify that the order is successfully placed and the thank you page is displayed to the customer.
4. View the source code of the thank you page. 

**Expected Result:**

1. The configuration 'allow_enhanced_conversions:true' should not be present in the Global Site Tag (gtag.js) within the source code of the thank you page.
2. User data should not be present on the thank you page. 


<Details>

<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/5d53cc7b-1a0d-4f21-8cb6-91039188c568

</Details>


***

### Verification of the Option to Enable Enhanced Conversions on the Onboarding Screen When the Merchant Has NOT already Accepted Terms of Service or using a new Google Ads account.

**Objective**: To verify the functionality of the option to enable Enhanced Conversions on the onboarding screen when using a new Google Ads account.

**Steps:**

1. Complete the onboarding steps from 1 to 3.
2. Fill out all required details on step 4 and click on 'create a paid campaign'.

**Expected Results:**

1. A pop-up modal should appear with the message "You’ve successfully set up Google Listings & Ads!"
2. Pagination icons should be visible with two pages.
3. The 'Next' button should appear in the bottom right corner of the pop-up modal.
4. After clicking on the 'Next' button, the next page should open with the message "Optimize your conversion tracking with Enhanced Conversions" and body text.
5. A "Sign terms of service on Google Ads" button should be visible.
6. User can click on "Sign terms of service on Google Ads".
7. Another buttons "Back" and "Close" should appear.
8. Clicking on "Sign terms of service on Google Ads" button should open a new tab in Google Ads with Goals > Setting screen.
9. The Customer Data Terms section should be visible.
10. The user should be able to read the terms of customer data, and a checkbox should appear.
11. The user should be able to save after checking the checkbox.
12. After accepting the ToS condition, the modal should have a 'Confirm' button.
13. After clicking on the button, a 'Status successfully set' message should appear.


<Details>

<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/bcea9c39-abff-4f30-9cdd-74b9fff4f76d

</Details>
 
***

### Verification of Enhanced Conversion Status in GL&A Setting when merchant created/used a new Google Ads account

**Objective:** To verify if the Enhanced Conversion setting is enabled after enabling it from the onboarding screen when the merchant created/used a new Google Ads account.

**Steps:**

1. Follow the previous Test Case to enable Enhanced Conversion from the onboarding screen.
2. Navigate to WP Dashboard > Marketing > Google Listing & Ads > Settings.
3. Scroll down the page and locate the option 'Enhanced Conversion Tracking'.

**Expected Result:**

The Enhanced Conversion Tracking setting should be enabled in the toggle.

***


