## Onboarding Success Modal

### Verification of the Option to Enable Enhanced Conversions on the Onboarding Screen When the Merchant Has NOT already Accepted Terms of Service or using a new Google Ads account.

**Objective**: To verify the functionality of the option to enable Enhanced Conversions on the onboarding screen when using a new Google Ads account.

**Steps:**

1. Complete the onboarding steps from 1 to 3.
2. Fill out all required details on step 4 and click on 'Complete setup'.

**Expected Results:**

1. A pop-up modal should appear with the message "You’ve successfully set up Google Listings & Ads!"
2. Pagination icons should be visible with two pages.
3. The 'Next' button should appear in the bottom right corner of the pop-up modal.
4. After clicking on the 'Next' button, the next page should open with the message "Optimize your conversion tracking with Enhanced Conversions" and instructions to enable it.
5. A "Enable Enhanced Conversions" button should be visible.
6. User can click on "Sign terms of service on Google Ads".
7. Another button "Back" to reach back to previous screen should appear.
8. Clicking on the "Enable Enhanced Conversions" button should open a new tab in Google Ads with Goals > Setting screen.
9. An Enhanced conversions screen with a checkbox to enable enhanced conversions should appear.
10. After selecting the checkbox "Turn on enhanced conversions" option 'Review and agree to customer data terms to continue' popup should appear with the options 'Agree' and 'Cancel'. 
11. After accepting the term by clicking the 'Agree' button, an option to select 'Google Tag' should appear. 
12. Select 'Google Tag' from the drop-down, click 'Save' and navigate back to the plugin setting onboarding screen. 
13. A message "We’ve successfully set up Enhanced Conversions for your store!"  should appear. 

<Details>

<summary>Demo Video</summary>


https://github.com/ankitguptaindia/sample/assets/6384299/8966e35a-6340-4740-a42e-eb4072de84a4


</Details>
 
***

### Verification of the Option to Enable Enhanced Conversions on the Onboarding Screen When Merchant Has Already Accepted Terms of Service

**Objective:** To verify the functionality of the option to enable Enhanced Conversions on the onboarding screen when the merchant has already accepted the Terms of Service.

**Steps:**

1. Complete the onboarding steps from 1 to 3.
2. Fill out all required details on step 4 and click on 'Create a paid ad campaign'. 
3. Add audience and budget details and click 'Complete setup'. 

**Expected Results:**

1. A pop-up modal should appear with the message "You’ve successfully set up Google Listings & Ads!"
2. Pagination icons should be visible with two pages.
3. The 'Next' button should appear in the bottom right corner of the pop-up modal.
4. After clicking on the 'Next' button, the next page should open with the message "Your Enhanced Conversions are almost ready" and body text.
5. Buttons such as 'Confirm' and 'Back' should be visible.
6. After clicking on the 'Confirm' button, a 'We’ve successfully set up Enhanced Conversions for your store!' message should appear. 

<Details>
<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/3e51e3d7-e37a-4964-84de-79634d8b5031

</Details

 
***

## Settings Screen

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


https://github.com/ankitguptaindia/sample/assets/6384299/cb30e920-b2cf-4f9a-a247-2246aaee3074


</Details>

***



### Verification of Enhanced Conversion Status in GL&A Setting when not Enabled from the Onboarding Screen without Terms and Conditions accepted. 

**Objective:** To verify the functionality of Enhanced Conversion Status in GL&A Setting when not Enabled from the Onboarding Screen without Terms and Conditions accepted

**Steps:**

1. Complete the onboarding steps from 1 to 3.
2. Fill out all required details on step 4 and click on 'Create a paid ad campaign'. 

**Expected Results:**

1. A pop-up modal should appear with the message "You’ve successfully set up Google Listings & Ads!"
2. Pagination icons should be visible with two pages.
3. The 'Next' button should appear in the bottom right corner of the pop-up modal.
4. After clicking on the 'Next' button, the next page should open.
5. Buttons such as 'Maybe later', 'Create paid campaign' and 'Back' should be visible. 
6. After clicking on the 'Maybe later' button, the pop-up should be closed, and Enhanced Conversion should not be enabled.
7. To verify Enhanced Conversion status under the GL&A setting, go to the GL&A setting and locate the 'Enhanced Conversion Tracking' section.
8. An option to enable Enhanced Conversion should be available with the button status 'Enable Enhanced Conversions'.

<Details>
<summary>Demo </summary>

![Screenshot 2024-04-24 at 2 39 16 PM](https://github.com/ankitguptaindia/sample/assets/6384299/dffc151e-843d-481f-96e5-49d79a52b492)

</Details

***


### Verification of Enhanced Conversion Status in GL&A Setting when not Enabled from the Onboarding Screen with Terms and Conditions accepted.

**Objective:** To verify the functionality of Enhanced Conversion Status in GL&A Setting when not Enabled from the Onboarding Screen with Terms and Conditions accepted. 

**Steps:**

1. Complete the onboarding steps from 1 to 3.
2. Fill out all required details on step 4 and click on 'Create a paid ad campaign'. 

**Expected Results:**

1. A pop-up modal should appear with the message "You’ve successfully set up Google Listings & Ads!"
2. Pagination icons should be visible with two pages.
3. The 'Next' button should appear in the bottom right corner of the pop-up modal.
4. After clicking on the 'Next' button, the next page should open with the message "Optimize your conversion tracking with Enhanced Conversions" and instructions to enable it.
5. A "Enable Enhanced Conversions" button should be visible.
6. Clicking on the "Enable Enhanced Conversions" button should open a new tab in Google Ads with Goals > Setting screen.
7. An Enhanced conversions screen with a checkbox to enable enhanced conversions should appear, skip this checkbox as unchecked and move to 'Customer data terms' and mark this as checked.
8. Now verify Enhanced Conversion status under the GL&A setting, go to the GL&A setting and locate the 'Enhanced Conversion Tracking' section.

<Details>
<summary>Demo </summary>

https://github.com/ankitguptaindia/sample/assets/6384299/b991fa86-682b-46cf-97fe-8c3b683c5658


</Details

***

## Front-end tags


### Verification of Enhanced Conversion Status in Global Site Tag

**Objective:** To ensure that the Enhanced Conversion Tracking status is correctly reflected in the Global Site Tag and that user data is appropriately encrypted on the order received page.

**Steps:** 

1. If the Enhanced Conversion setting is not already enabled, navigate to WP Dashboard > Marketing > Google Listing & Ads > Settings and enable it.
2. Add a product to the cart and proceed to complete the checkout process.
3. Verify that the order is successfully placed and the thank you page is displayed to the customer.
4. View the source code of the thank you page. 

**Expected Result:**

1. The configuration '"allow_enhanced_conversions":true}' should be present in the Global Site Tag within the source code of the thank you page.
2. User data should be present in encrypted form on the thank you page. As shown in the screenshot. 

<Details>

<summary>Screenshot</summary>

| Enhanced Conversion Tracking Status | Source Code of Thank you page |
|--------|--------|
|![Screenshot 2024-04-20 at 5 39 35 PM](https://github.com/ankitguptaindia/sample/assets/6384299/34c16aaa-266b-4e53-8cfd-c0a0fe41560f)| ![Screenshot 2024-03-12 at 8 10 45 PM](https://github.com/woocommerce/google-listings-and-ads/assets/6384299/2fba00dc-2607-45c4-a160-c0761caf8024) | 

</Details>

<Details>
<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/64eed838-3011-432d-bd13-6982fbd20509

</Details>

***

###  Verification of Enhanced Conversion Status in Global Site Tag (When Setting is Disabled)

**Objective:** To verify that the Enhanced Conversion Tracking Config is not reflected in the Global Site Tag (gtag.js) and user data is not available on the order received source page when the setting is disabled.

**Steps:**

1. Ensure that the Enhanced Conversion setting is disabled from WP Dashboard > Marketing > Google Listing & Ads > Settings.
2. Add a product to the cart and proceed to complete the checkout process.
3. Verify that the order is successfully placed and the thank you page is displayed to the customer.
4. View the source code of the thank you page. 

**Expected Result:**

The configuration 'allow_enhanced_conversions:true' should not be present in the Global Site Tag (gtag.js) within the source code of the thank you page.



<Details>

<summary>Demo Video</summary>

https://github.com/ankitguptaindia/sample/assets/6384299/5d53cc7b-1a0d-4f21-8cb6-91039188c568

</Details>


