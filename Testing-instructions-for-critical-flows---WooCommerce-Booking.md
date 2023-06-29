# Please follow the below instructions to execute/run cases mentioned in the critical flow.

## Can activate the plugin without any error

The plugin should be installed and activated without any error or trouble.

**Steps:**

1. Download the Plugin zip from Woo account or Github
2. Install the plugin zip in the Plugin Uploader screen of the store

**Expected Result-** Plugin should install without any errors. 

***


## Can see message when core plugin (WooCommece) is not active

<Details> <Summary> Screenshot </Summary> 

![Screenshot 2023-06-22 at 7 57 53 PM](https://github.com/ankitguptaindia/sample/assets/6384299/dd2fac04-0864-4d08-84e8-79965e9f396c)

</Details> 


As this plugin is an extension of WooCommerce so plugin should check the active status of WooCommerce when activating.
If Woocommerce is not Active then it should give Notice in the admin area to Activate WC first.

**Expected Result-** 

A message should appear for the admin to activate the core plugin.

***


## Booking extension-related tabs/setting in the dashboard  


1. Go to Dashboard
2. Click on the Booking Tab

<Details> <Summary> Screenshot </Summary> 

![Screenshot 2023-06-22 at 8 00 13 PM](https://github.com/ankitguptaindia/sample/assets/6384299/143d5ba7-b62c-4179-962e-adb440be6a79)

</Details> 


**Expected Result-**

After activating the Booking extension, below listed tabs should appear in Dashboard.

- All Bookings
- Resources
- Add Booking
- Calendar
- Send Notifications
- Settings

***

## Can create Booking product

Admin should be able to create Booking products in WooCommerce Product Section

1. Click on Products > Add New 
2. Add product name and description
3. Select the [Bookable product](https://woocommerce.com/document/woocommerce-bookings-store-manager-guide/#section-1) option from the 'Product data' dropdown
4. Add all required details like Booking duration, [Availability details](https://woocommerce.com/document/woocommerce-bookings-store-manager-guide/#availability), [cost](https://woocommerce.com/document/woocommerce-bookings-store-manager-guide/#costs-for-bookable-products), etc according to the requirement 
5. Publish the product



**Expected Result-** Booking should be created as per the setting used in product details. 
***

## Can create Booking with duration -  'Fixed block of' 	

Select option 'Fixed block of'  + Duration + Unit (Day(s) / Month(s) / Hour(s) / Minute(s))

**Expected Result-**

In Frontend, block should be available as per the setting set in the booking details.

***

## Can create Booking with duration 'Customer defined blocks of' 

1. Select option 'Customer defined blocks of'  + Duration + Unit (Day(s) / Month(s) / Hour(s) / Minute(s))

2. Set Minimum duration & Maximum duration (The min/max allowed duration the user can input.)

In Frontend, Block should available as per the setting set in the backend.

***For example, if the settings are as follows-***

Booking duration - Customer defined blocks of - 1 Day(s)

 - Minimum duration - 2

 - Maximum duration - 4 


<Details> <Summary> Screenshot </Summary> 

![Screenshot 2023-06-22 at 8 51 23 PM](https://github.com/ankitguptaindia/sample/assets/6384299/24c30608-9183-462f-9756-24cacf8b18ed)

</Details>

**Expected Result-** 
1. The user can select a minimum of 2 days, or a maximum of 4 days, or 3 days as well. 

2. When selecting 4 days as a duration. The calendar should auto-select 4 days as highlighted. 

***

## Can create Booking with Different Calendar Display Mode 

Choose how the calendar is displayed on the booking form to the shopper.  
- Calendar always visible 
- Display calendar on click

**Expected Result-** 
- By default, the calendar is set to always show. So the calendar should appear on page load in frontend.

***

## Can open Calendar on click in frontend 

1. Make the booking setting 'Display calendar on click'
2. As a shopper, in the frontend the calendar should open on click 

<Details> <Summary> Screenshot </Summary> 

| Setting | Frontend |
|--------|--------|
|![Screenshot 2023-06-22 at 9 23 37 PM](https://github.com/ankitguptaindia/sample/assets/6384299/321f4f76-928c-4f8d-88e6-7450e9dea025)|![Screenshot 2023-06-22 at 9 24 51 PM](https://github.com/ankitguptaindia/sample/assets/6384299/41c7a5c2-a2f0-42b3-8461-27d63b44b0b8)|

</Details> 

**Expected Result-** 

- When setting is set to -'Display calendar on click' calendar should open on click.

***

## Can make a booking with an Hour/Day/Month/Minute slot

1. Log in as a shopper 
2. Open the booking product and select the slot
3. Add slot to cart and checkout
4. Shopper receive an email with booking details
5. Shopper can find Booking details in My Account > Booking 

<Details> <Summary> Screenshot </Summary>

![image](https://github.com/ankitguptaindia/sample/assets/6384299/13965616-6bb6-4802-bdf9-ceaa42cd2be6)

</Details> 

**Expected Result-** 

Shopper can make booking without any errors.

***

## Create Booking which requires confirmation: 

1. Create a Booking product and fill in all details in the bookings fields
2. Check the setting checkbox 'Requires confirmation?'
3. Save all settings

**Expected Result-** Booking should have 'Check Availbility' button below on the calendar. 

***

## Book a slot that requires confirmation

1. Shopper book a slot that requires confirmation
2. Receive an email about the pending confirmation
3. Receive an email booking confirmation when confirmed by Marchant

**Expected Result-** 

Shopper can make booking and checkout page should have 'Subject to confirmation' and 'Request Confirmation' buttons. 

***
