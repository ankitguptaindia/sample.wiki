

***
### Please follow the below instructions to execute/run cases mentioned in the critical flow.
***


### Plugin Installation & Configuration

### Merchant can activate the plugin without any error/trouble on the WP store

**Objective**:
Ensure seamless activation of the "Google Listing and Ads" plugin on the WP store without encountering any errors or issues.

**Steps:**

1. Navigate to WP Dashboard > Plugins > Add New Plugin > Search Plugins.
2. Search for the plugin with the name 'Google Listing and Ads.'
3. Click on 'Install Now.'
4. Activate the plugin.

**If utilizing a development version of the plugin for testing purposes:**

1. Download the plugin zip file from GitHub/clone the plugin and create a build.
2. Go to WP Dashboard > Plugins > Add New Plugin > Upload Plugins.
3. Upload the plugin zip in the Plugin Uploader screen.
4. Activate the plugin.

**Expected Result:**

1. The plugin should be installed and activated without any errors, ensuring a smooth installation. 
2. The log file should be clear after activation of the plugin. 

***

### Verify that the plugin appropriately checks the active status of WooCommerce during activation. 

**Objective:** Verify that the plugin appropriately checks the active status of WooCommerce during activation, providing a notification if WooCommerce is not installed or active. Additionally, ensure that no fatal errors occur if WooCommerce is not activated.


**Test Steps:**

1. Follow the previous step of "Merchant can activate the plugin without any error/trouble on the WP store".  

**Expected Result:**

1. If WooCommerce is not installed or active, the plugin should display a notice in the admin area instructing the user to activate WooCommerce first.
2. Importantly, no fatal errors should occur. 

<Details> 

![Screenshot 2024-01-18 at 9 30 57 PM](https://github.com/ankitguptaindia/sample/assets/6384299/0f4fbee9-2788-4d75-96fe-39ca585c5286)

</Details> 

***

### Check 'Google Listings and Ads' related tabs and settings should appear on the Dashboard. 

**Objective:**

Following the activation of the 'Google Listings and Ads' plugin, specific tabs and settings should be visible within the wp-admin dashboard to facilitate further configuration and usage.

**Steps:**

1. Successfully activate the plugin following the provided steps in the previous case.

**Expected Result:**

1. 'Get Started' tab should be visible just below the Plugin Name in the Plugin listing page.
2. Under WP Dashboard > Marketing, the 'Google Listings & Ads' Tab should now be present.
3. Clicking on the 'Google Listings & Ads' Tab should lead to the appearance of an onboarding screen, guiding the user through the initial setup process. 

<Details> 

![Screenshot 2024-01-18 at 9 45 07 PM](https://github.com/ankitguptaindia/sample/assets/6384299/b85a5961-9268-4188-b42e-ae3d257c2497)

</Details> 

***

### Setup and Onboarding

### Verify the plugin-related information and the setup initiation option on the onboarding screen

**Objective:** On the onboarding screen, feature an introductory video with a play/pause icon and an active 'Start Listing Product' button.

**Steps:**

1. Navigate to WP Dashboard > Marketing > Click on 'Google Listing & Ads' button.

<Details> 

![Screenshot 2024-01-19 at 9 21 16 PM](https://github.com/ankitguptaindia/sample/assets/6384299/c22b6a5a-7e55-4f72-aa8d-8469618e9537)

</Details> 

**Expected Result:**

1. Display an Intro Video with Play/Pause functionality.
2. Ensure smooth video playback.
3. Confirm the 'Start Listing Product' button is in an active state.
4. Present additional plugin-related information and a 'Frequently Asked Questions' section at the bottom."

***

### Verify that the setup screen contains all necessary accounts to use the plugin feature.

**Steps:**

1. Click the 'Start Listing Product' button.
2. Page should redirect to the 'Set up your accounts' screen. 

**Expected Result:**

1. All account options should appear on the screen.
2. The WordPress.com card should appear with a 'Connect' button.
3. Other account cards, such as Google, Google Ads and Google Merchant Center, should be in a disabled state.
4. The 'Frequently Asked Questions' section should appear at the bottom."
5. The 'Continue' button should be inactive. 

<Details> 

![image](https://github.com/ankitguptaindia/sample/assets/6384299/03d04cac-2c47-4e75-b334-9b4a701b5197)


</Details> 

***

### Verify that the connection with WordPress.com should be established without any errors.

**Steps:**

1. Go to the 'Setup Your Accounts' screen.
2. Click on the 'Connect' button associated with WordPress.com.

**Expected Result:**

1. It should redirect the user to 'https://wordpress.com/jetpack/connect/authorize?......' screen.
2. The screen should prompt the user to enter their email ID and password for WordPress.com.
3. If the entered credentials are invalid, it should ask the user to enter correct credentials.
4. After entering correct credentials and a successful login, the WordPress.com card should display 'Connected' in green text.
5. The next account, 'Google', should become active with the 'Connect' button."

_**Note that if you are using a locally hosted WordPress site for testing/development, you can utilize [ngrok](https://ngrok.com/) to make the site publicly accessible for connection with WordPress.com.**_

<Details>

![Screenshot 2024-01-19 at 11 15 11 PM](https://github.com/ankitguptaindia/sample/assets/6384299/226abdd1-d141-437d-9aa3-3cf520b87619)

</Details> 

***


### Verify that the connection with Google is established without any errors and allows switching to new Google account.

**Steps:**

1. Navigate to the 'Setup Your Accounts' screen.
2. Click on the 'Connect' button associated with Google.  

**Expected Result:**

1. The process should initiate the Google authentication.
2. Prompt the user to enter their Google credentials.
3. If the credentials are invalid, request the user to provide correct login information.
4. It should show a screen to take additional access to the Google Account.
5. After successful login, the Google card should display 'Connected'.
6. Ensure no errors or issues during the connection process.
7. Provide an option for 'Or, connect to a different Google account'.
8. Clicking on 'Or, connect to a different Google account' should restart the connection process with Google.

<Details>

![Screenshot 2024-01-19 at 11 34 20 PM](https://github.com/ankitguptaindia/sample/assets/6384299/82604441-8d08-489e-91fe-3a182a5723ee)


</Details>

***

### Verify Google Ads Card Enabled After Successful Google Account Connection

**Steps:**

Connect the Google Account as described in the previous step.


**Expected Result:**
The Google Ads card should be enabled and an option to create an account should be provided.


<Details>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/096a9917-7552-4e3b-b968-a0896cfe9806)

</Details>

***

### Verify that the Merchant Can Create Google Ads Account from Google Ads Card

**Steps:**

1. Click on the "Create account" button on the Google Ads card.
2. A pop-up should appear for reading and accepting terms. Click on the checkbox labeled 'I have read and accept these terms'.
3. Click on 'Create account'.
4. Log in to your respective email account and accept the invitation.

**Expected Result:**

1. After successful creation of the Google Ads account, the Ads account should be created and appear as 'Connected'.
2. A message should appear stating 'Conversion measurement has been set up. You can create a campaign later.' 

<Details>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/ffa0b4cc-11cd-4d25-9b70-40fb3bc146d9)


</Details>

*** 

### Verify Merchant Can Connect with Different Google Ads Account if Already Connected with an Account.

**Steps:**

1. Merchant clicks on the option 'or, connect to a different Google Ads Account'.
2. After clicking on this option, the already connected Ads account should be disconnected. 

**Expected Result:**

1. Merchant should be able to see the 'Select an existing account' option as a drop-down.
2. All Google Ads accounts should appear as options in the drop-down.
3. After selecting a Google Ads account, the 'Connect' button should become active.
4. Click on the 'Connect' button.
5. The Ads account should be connected, and the status should appear as 'Connected' with a green checkmark.
6. A message stating 'Conversion measurement has been set up. You can create a campaign later.' should appear.

<Details>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/379bbf92-ccdf-4c99-a7b6-ffdce338db8f)


</Details>

***

### Verify Google Merchant Center Card Activation Without Connecting Google Ads Account. 

**Steps:**

1. Navigate to the 'Setup Your Accounts' screen.
2. Complete the connection with WordPress.com and Google, and skip the connection with the Google Ads account.
3. Locate the 'Google Merchant Center' setup card. 

**Expected Result:**

1. The 'Google Merchant Center' setup card should be active without requiring a connection with the Google Ads account.
2. The 'Continue' button should be disabled until the merchant connects the Google Ads account. 


<Details>


![Screenshot 2024-04-30 at 7 24 59 PM](https://github.com/ankitguptaindia/sample/assets/6384299/ab279939-3ac6-4b48-8700-6627aeefb1d9)


</Details>



### Verify that the connection with the Google Merchant Center account is successful.

**Steps:**

1. Locate the 'Google Merchant Center' setup card.
2. Click on the 'Create Account' button (visible only when GMC account is not created yet).

**Expected Result:**

1. After clicking on 'Create Account,' a new pop-up should open, prompting the user to accept terms and conditions.
2. Upon checking the T&C checkbox, the 'Create Account' button should become active.
3. After successful account creation, the Google Merchant Center card should display as 'Connected'. 
4. It should also provide an option to 'connect to a different Google Merchant Center account'. 
5. If 'Google Merchant Center' account is already created, it should provide the option to select from an existing account. 

<Details>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/338f2095-16bf-4edb-b324-6510712ecdfe)



</Details>

AAA 

***

### Validate that the 'Continue' button to reach the next step of the onboarding screen ('Configure Product Listings') is active only when all required accounts are connected.

**Steps:**

1. Complete the setup of WordPress.com, Google,Google Ads and Google Merchant Center accounts as per the previous steps.
2. Navigate to the 'Configure Product Listings' section.

**Expected Result:**

1. Confirm that the 'Continue' button is inactive as long as any of the required accounts (WordPress.com, Google, Google Ads, Google Merchant Center) are not connected.
2. The 'Continue' button should become active only when all the required accounts are successfully connected.

<details>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/295d0ee0-861d-4c4f-84ad-ac9ac6afbcb5)


</details>

***

### Test Case - Verify the ability to navigate back to the previous step. 

**Steps:**

Navigate to the 'Configure Product Listings' section and Click back to 'Set up your accounts' step

**Expected Result:**

1. Confirm the presence of a top navigation bar.
2. Ensure successful navigation back to the previous step.
3. Validate that all relevant information and configurations are retained when navigating back.

*** 

### Verify the "Configure Product Listings" Screen Display on the 'Continue' Button Click

**Test Steps:**

1. Complete all required actions from step 1.
2. Click on the 'Continue' button.
3. Verify that a screen titled 'Configure Your Product Listings' appears. 

**Expected Results:**

1. An image should be displayed illustrating how the product will appear on Google.
2. The second step of the navigation tabs should be active.
3. The third step should remain inactive and not clickable until fields of step 2 are completed.
4. Ensure that input fields such as 'Audience', 'Shipping Rates', 'Shipping Times', and 'Tax Rate (required for U.S. only)' are visible on the screen.

<Details>

<summary>Screenshot</summary>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/c935154c-cba5-4b00-9ba9-d1aedb36668a)


</Details>


***

### Verify Product Listing > Audience > Language, Matches Store Language

**Test Steps:**

1. Navigate to Product Listing > Audience > Language > Default language.

**Expected Result:**

1. The language displayed should match the store language.
2. The language radio button should be automatically selected. 

<Details>

<summary>Screenshot</summary>

![Screenshot 2024-01-26 at 5 47 28 PM](https://github.com/ankitguptaindia/sample/assets/6384299/a5f41968-7dd4-4628-9b9c-a5d1f0d67cdc)


</Details>

***


### Verification of Location Setting for Audience Options

**Test Steps:**

1. Navigate to the location setting for the Audience.

**Expected Results:**

1. Two options with radio buttons should appear:
 a) 'Selected countries only'
 b) 'All countries'
2. When selecting 'Selected countries only', a select box should open to allow the selection of specific countries.
3. When selecting 'All countries', no select box should appear, indicating that all countries have been selected automatically.

***


### Verify Tax rate (required for U.S. only) card should only be displayed when the US is selected in the Location field.

**Test Steps:**

1. Navigate to the location setting for the Audience.
2. Select the option 'Selected countries only'.
3. Select the United States (US) from the list.

**Expected Result:**

The Tax rate (required for U.S. only) card should be visible at the bottom.

<Details>

<summary>Screenshot</summary>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/5b900c72-e7bb-44d5-a7ca-08a8d84e73c3)


</Details>

***

### Verify Tax rate (required for U.S. only) should not be displayed when the US is not selected in the list.

**Test Steps:**

1. Navigate to the location setting for the Audience.
2. Select the option 'Selected countries only'.
3. If the US is already selected, remove it from the list by clicking the 'x' icon.
4. Verify that the US is not included in the selected countries list.

<Details>

<summary>Screenshot</summary>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/506d5422-f466-4aed-88ef-20da2608a5f8)



</Details>

**Expected Result:**

The Tax rate (required for U.S. only) card should not be visible at the bottom.

***

### Verification of Shipping Rates Settings Functionality

**Test Steps:**

1. Navigate to the Shipping Rates setting on the 'Configure Your Product Listings' screen of the onboarding interface.

![Screenshot 2024-02-09 at 9 01 32 PM](https://github.com/ankitguptaindia/sample/assets/6384299/6a1c8526-6448-47c2-8441-e88cb1752797)


**Expected Results:**

1. Verify that the Shipping Rates title is displayed with the label 'Your estimated shipping rates and times will be shown to potential customers on Google.' and the 'Read More' tab is visible.

2. After clicking on the 'Read More' tab, confirm that a new page opens in a new tab with the relevant details.

3. Check that the option 'Recommended: Automatically sync my store’s shipping settings to Google' is checked by default, accompanied by the helper text: "My current settings and any future changes to my store’s shipping rates and classes will be automatically synced to Google Merchant Center."

4. Ensure that other options such as 'My shipping settings are simple. I can manually estimate flat shipping rates.' and 'My shipping settings are complex. I will enter my shipping rates and times manually in Google Merchant Center.' are visible on the card.


***


### Verify "My Shipping Settings are Simple" Flat Shipping Rates Option

**Test Steps:**

1. Navigate to the Shipping Rates setting on the 'Configure Your Product Listings' screen of the onboarding interface.
2. Select the option from the card 'My shipping settings are simple. I can manually estimate flat shipping rates.'
3. Verify that the 'Estimated shipping rates' fields are opened.

**Expected Result:**

- If the value in the "Estimated shipping rates" field is set to 0, the "Free shipping for all orders" tag should be displayed.
- If the value in the "Estimated shipping rates" field is greater than 0, the "I offer free shipping for orders over a certain price" field should be displayed.
- If the value in the "I offer free shipping for orders over a certain price" field is set to "Yes", the "Minimum order to qualify for free shipping" field should be displayed.

***

### Verify "My Shipping Settings are Complex" Option works as expected. 

**Test Steps:**

1. Navigate to the Shipping Rates setting on the 'Configure Your Product Listings' screen of the onboarding interface.
2. Select the option from the card 'My shipping settings are complex. I will enter my shipping rates and times manually in Google Merchant Center.'

**Expected Result:**

- Verify that the helper text 'I understand that if I don’t set this up manually in [Google Merchant Center](https://www.google.com/retail/solutions/merchant-center/), my products will be disapproved by Google.' is visible.
- Ensure that the "Continue" button is enabled.
- After clicking on the "Continue" button, confirm that it redirects to the 'Confirm store requirements' screen.

***



