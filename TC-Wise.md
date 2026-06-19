## Plugin Installation & Activation

## Description

This test verifies that the plugin can be installed and activated successfully in a WordPress environment and that dependency requirements are handled correctly. 

## Test Steps

### Scenario 1: WooCommerce is not installed or inactive

1. Ensure WooCommerce is not installed or is deactivated.
2. Navigate to **WordPress Admin → Plugins → Add New → Upload Plugin**.
3. Upload the plugin `.zip` file and click **Install Now**.
4. After installation completes, review the plugin entry on the Plugins page.

### Expected Results

* The plugin installs successfully.
* The **Activate** button is disabled due to the missing WooCommerce dependency.
* A dependency notice is displayed indicating that WooCommerce must be installed and activated before the plugin can be activated.
* The plugin cannot be activated until WooCommerce is active.


### Scenario 2: WooCommerce is installed and active

1. Install and activate WooCommerce.
2. Navigate to **WordPress Admin → Plugins**.
3. Activate the plugin.

### Expected Results

* The plugin activates successfully without errors.
* No PHP errors, warnings, or browser console errors are present.
* The plugin is ready for configuration and use.

-----


## Verify Wise Payment Gateway Visibility & Settings Access

### Description

This test verifies that the Wise payment gateway is correctly registered with WooCommerce, appears in the Payments settings, and that administrators can access and configure its settings. It also validates the behaviour when the gateway is disabled versus enabled.

### Test Steps

1. Navigate to **WP Admin → WooCommerce → Settings → Payments**.
2. Locate the **Wise Payment Gateway** in the list of available payment methods.
3. Verify that the gateway is visible in the Payments table.
4. Click **Manage** next to the Wise payment gateway.

### Expected Results

* The **Wise Payment Gateway** is listed under **WooCommerce → Settings → Payments**.
* Clicking **Manage** opens the Wise settings page.
* All gateway configuration options are displayed correctly.
* If the gateway is disabled, the **Enable** Wise Payment Gateway setting is available and can be enabled.
* If the gateway is enabled, its settings and configuration options are accessible.
* No PHP errors, warnings, or browser console errors are present while viewing or managing the settings.

------

