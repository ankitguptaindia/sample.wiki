# Please follow the below instructions to execute/run cases mentioned in the critical flow.

### Marchant can activate the plugin without any error/trouble on the WP store

**Objective**:
Ensure seamless activation of the "Google Listing and Ads" plugin on the WP store without encountering any errors or issues.

**Steps:**

1. Navigate to WP Dashboard > Plugins > Add New Plugin > Search Plugins.
2. Search for the plugin with the name 'Google Listing and Ads.'
3. Click on 'Install Now.'
4. Activate the plugin.

**If utilizing a development version of the plugin for testing purposes:**

1. Download the plugin zip file from GitHub.
2. Go to WP Dashboard > Plugins > Add New Plugin > Upload Plugins.
3. Upload the plugin zip in the Plugin Uploader screen.
4. Activate the plugin.

**Expected Result:**

1. The plugin should be installed and activated without any errors, ensuring a smooth installation. 
2. The log file should be clear after activation of the plugin. 

***

### Compatibility Check: Ensuring WooCommerce Presence

**Objective:** Verify that the plugin appropriately checks the active status of WooCommerce during activation, providing a notification if WooCommerce is not installed or active. Additionally, ensure that no fatal errors occur if WooCommerce is not activated.


**Test Steps:**

1. Follow the previous step of "Marchant can activate the plugin without any error/trouble on the WP store".  

**Expected Result:**

1. If WooCommerce is not installed or active, the plugin should display a notice in the admin area instructing the user to activate WooCommerce first.
2. Importantly, no fatal errors should occur. 

![Screenshot 2024-01-18 at 9 30 57 PM](https://github.com/ankitguptaindia/sample/assets/6384299/0f4fbee9-2788-4d75-96fe-39ca585c5286)

***

Check 'Google Listings and Ads' related tabs and settings should appear on the Dashboard. 

**Objective:**
Following the activation of the 'Google Listings and Ads' plugin, specific tabs and settings should be visible within the wp-admin dashboard to facilitate further configuration and usage.

**Steps:**

Successfully activate the plugin following the provided steps in the previous case.

**Expected Result:**

1. 'Get Started' tab should be visible just below the Plugin Name in the Plugin listing page.
2. Under WP Dashboard > Marketing, the 'Google Listings & Ads' Tab should now be present.
3. Clicking on the 'Google Listings & Ads' Tab should lead to the appearance of an onboarding screen, guiding the user through the initial setup process. 

![Screenshot 2024-01-18 at 9 45 07 PM](https://github.com/ankitguptaindia/sample/assets/6384299/b85a5961-9268-4188-b42e-ae3d257c2497)

***








