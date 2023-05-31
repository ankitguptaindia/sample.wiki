Booking extension -  Getting Started Test Case
------



**Check - Plugin installation and Activation**

**Description-**

Plugin should be installed and activated without any error or trouble.



**Test steps-**

1. Download Plugin zip from Woo account or Github
2. Install plugin zip in Plugin Uploader screen



**Expected result-**

Plugin should install without any errors.

------

**Check - Plugin should check core plugin to be installed.**

**Description-**

As this plugin is extension of WooCommerce so plugin should check active status of WooCommerce when activating.

**Test steps-**

1. Download Plugin zip from Woo account or Github
2. Install plugin zip in Plugin Uploader screen

**Expected result**

If Woocommerce is not Installed / Active then it should give Notice in admin area to Activate WC first.

-----

Check Booking extension related tabs and setting should appear in wp-admin dashboard
After activating Booking extension, below listed tabs should appear in Dashboard.

Booking

- All Bookings
- Resources
- Add Booking
- Calendar
- Send Notifications
- Settings

**Test steps**

1. Go to WP-ADMIN
2. Click on Booking Tab

**Expected result**
All tabs should appear as expected.