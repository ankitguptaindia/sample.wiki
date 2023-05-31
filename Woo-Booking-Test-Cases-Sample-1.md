# Booking extension -  Getting Started Test Case


## Check - Plugin installation and Activation

**Description-**

The plugin should be installed and activated without any error or trouble.

**Test steps-**

1. Download Plugin zip from Woo account or Github
2. Install plugin zip in Plugin Uploader screen

**Expected result-**

Plugin should install without any errors.

------

## Check - Plugin should check core plugin to be installed

**Description-**

As this plugin is an extension of WooCommerce so plugin should check the active status of WooCommerce when activating.

**Test steps-**

1. Download Plugin zip from Woo account or GitHub
2. Install the plugin zip in the Plugin Uploader screen

**Expected result**

If Woocommerce is not Installed / Active then it should give Notice in admin area to Activate WC first.

-----


## Check Booking extension related tabs and settings should appear in the wp-admin dashboard

**Description-**  After activating the Booking extension, below listed tabs should appear in Dashboard.

Booking:

- All Bookings
- Resources
- Add Booking
- Calendar
- Send Notifications
- Settings

**Test steps**

1. Go to WP-ADMIN
2. Click on the Booking Tab

**Expected result**

All tabs should appear as expected.

![](https://i.imgur.com/GKNhDEk.jpg)


-----


## Check for Booking type product creations

**Description-** Admin/Store owner should able to create Booking products WooCommerce Products Section

**Test steps-**

1. Click on Products
2. Add a New
3. Add Product name and description
4. Select the "Bookable Product" option from the Product Data dropdown
5. Add all required details in related fields
6. Publish the product

![](https://i.imgur.com/38QNzOA.jpg)

**Expected result-**

The product should publish without any errors.

----

## Availability Settings - Max bookings per block

**Description-**  This setting is being used for maximum bookings allowed for each block. Users should not be able to book products after reaching this limit.

**Test steps-**

1. Set "Fixed block of 1 hour" in Booking duration setting.
2. Go to product settings > Availability.
3. Set any positive number (e.g., 2) in the "Max bookings per block" text box.
4. Save settings.
5. Go to the product view on the frontend (FE).
6. Book any date in the future.
7. Complete the checkout process.
8. Re-book the same product in the same time slot.
9. Checkout the product.
10. Now, try to book the same product in the same time slot as booked in the previous steps.
11. The system should NOT allow you to book a new slot.

**Expected result-**

1. Users should be able to book products according to the setting set in "Max bookings per block"
2. Overbooking should not be allowed.

