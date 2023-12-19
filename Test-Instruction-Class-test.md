# Please follow the below instructions to execute/run cases mentioned in the critical flow.

## Admin can activate the plugin without error

The plugin should be installed and activated without any error or trouble.

**Steps:**

1. Download the Plugin zip file.
2. Install the plugin zip in the Plugin Uploader screen of the site.

**Expected Result-** 

The plugin should be installed without any error. 

***

## Plugin should show an error message when activating the un-supported PHP version. 

**Steps:**

1. Downgrade PHP version if using =< PHP 7.4
2. Activate the plugin 

**Expected Result-** 

1. Plugin should show a warning notice on activation. 
2. Plugin setup/setting buttons should not appear. 

![Screenshot 2023-12-18 at 8 11 55 PM](https://github.com/ankitguptaindia/sample/assets/6384299/8f91f152-289c-483a-92e0-6a71e7ea11f7)



*** 

## Plugin Activation Banner Display



**Steps:**

1. Navigate to the WordPress admin dashboard.
1. Go to the "Plugins" section.
1. Locate and activate the ClassifAI plugin.

**Expected Result-** 

Upon successful activation, a banner should be displayed in the header area.

1. The banner text should have: "Congratulations, the ClassifAI plugin is now activated".
1. The banner should include a button labelled 'Start Setup'.


***
***
***


### NLU - Classify Content Setting Check - Admin Screen Settings

The objective of this test case is to ensure the functionality and configuration of the NLU (Natural Language Understanding) - Classify Content settings on the admin screen.

**Steps:**

1. Navigate to WP Dashboard > Tools > ClassifAI > Language Processing > IBM Watson > Natural Language Understanding Screen.
2. Check the setting 'Classify Content'.
3. Scroll to the bottom of the setting page and enable the setting 'Post Types to Classify'.
4. Select 'Post' and 'Pages'.
5. Enable checkbox for 'Category' and select 'Watson Category' from the dropdown.
6. Save the setting by clicking the 'Save Changes' button.


**Expected Result:**

1. The 'Classify Content' setting should be visible.
2. The 'Post Types to Classify' setting should be present at the bottom of the page.
3. 'Post' and 'Pages' should be selectable options for content classification.
4. After saving changes, there should be a success message indicating that the changes were saved successfully.
5. The settings should persist after saving, and the selected post types should remain enabled.


***

### NLU - Classify Content Setting Check - Setting Output on Post/Page Screen

The objective of this test case is to ensure the functionality and configuration of the NLU (Natural Language Understanding) - Classify Content settings on the page and post screen.

**Steps:**

1. Navigate to WP Dashboard > Tools > ClassifAI > Language Processing > IBM Watson > Natural Language Understanding Screen.
2. Check the setting 'Classify Content'.
3. Scroll to the bottom of the setting page and enable the setting 'Post Types to Classify'.
4. Select 'Post' and 'Pages'.
5. Enable checkbox for 'Category' and select 'Watson Category' from the dropdown.
6. Save the setting by clicking the 'Save Changes' button.

**Expected Result:**

1. Navigate to WP Dashboard > Pages or Posts
2. Open any Post/Page or create a new Post/Page
3. Look at Post/Page editor right-hand sidebar section
4. 'Watson Categories' section should appear. 


***

