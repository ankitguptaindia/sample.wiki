### Verification of the Option to Enable Enhanced Conversions on the Onboarding Screen When Merchant Has Already Accepted Terms of Service

**Objective:**

To verify the functionality of the option to enable Enhanced Conversions on the onboarding screen when the merchant has already accepted the Terms of Service.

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
 
----

### Verification of Enhanced Conversion Status in GL&A Setting After Enabling from the Onboarding Screen. 

**Objective:**

To verify if the Enhanced Conversion setting is enabled after enabling it from the onboarding screen.

**Steps:**

1. Follow the previous Test Case to enable Enhanced Conversion from the onboarding screen.
2. Navigate to WP Dashboard > Marketing > Google Listing & Ads > Settings.
3. Scroll down the page and locate the option 'Enhanced Conversion Tracking'.  

**Expected Result:**

The Enhanced Conversion Tracking setting should display a button with the status 'Disable'.

***

Verification of Enhancment Conversation Status in global site tag.

If Enhanced Conversion Tracking is enabled from setting, verify 'allow_enhanced_conversions:true' config appear in Global site tag and user data appear on order received page. 

Steps - 

1. Enable Enhancment Conversation setting from WP Dashboard > Marketing > Google Listing & Ads > Settings if not enabled. 
2. Add a product to cart and complete the checkout.
3. Verify that order is place successfully and thank you page appear for customer. 
4. View source of the thank you page.

Expected Result:

1. Find the config 'allow_enhanced_conversions:true' should be available 
2. 




