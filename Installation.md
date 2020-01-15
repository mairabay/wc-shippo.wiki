# Installation Instructions

After installing and activating the plugin, you need to add the following configuration to make it work:

## General plugin setup:

1. Go into your WP-Admin and click **WooCommerce/Settings** in the left menu
1. Click on the **Shipping** tab
1. Click on the **WC-Shippo** link (it will be between _Shipping classes_ and _WooCommerce Services_ ).
1. **Shipping Method Title**: If you would like to see a different name for this plugin in your WooCommerce shipping settings page, you can change it in the _Shipping Method Title_ box. If you have WCMp, this can be used to change the name of the shipping method that the vendors see in the shipping settings of the Vendor Dashboard.
1. **Shippo API Token**: In order to use this plugin, you need to get an API token from Shippo. Find out how to get one [here](https://support.goshippo.com/hc/en-us/articles/360026412791-Managing-Your-API-Tokens).
1. **License Key**: In order to use this plugin, you also need to get a License Key from us. You can get one by signing up for our one of plans here. 
    - Note: **even if you want to use the free version, you still need a License Key**.
1. **Exchange Rate Buffer**: Enter the percentage of buffer you want added to the exchange rate calculation, if applicable to your store. Read more details [here](#exchange-rate-buffer).
1. **Use Store Address if Vendor Missing**: Should be checked in most cases. Unchecking can help debugging. See details [here](#use-store-address-if-vendor-missing).

## Exchange Rate Buffer:

If the currency of your checkout can be (at any time):

1. different than that of your store (or, if you have WCMp, different than that of your sellers' countries currencies) 
1. **AND** different than that of your buyers' countries currencies
    - you can add a buffer (in %) to make sure you will not lose money in the exchange rate.

This is useful in case the exchange rate goes against you between the time you charge the buyer for shipping and the time you (or the sellers) buy the Shippo label.

- For example: your store is in CAD and you charge the buyer in USD.
    - The exchange rate when the buyer made the purchase was 1 USD = 1.20 CAD.
    - The shipping cost 30 USD = 36 CAD.
    - The next day, you get all the products in the order, put them in a box and go buy your Shippo label. But now the exchange rate is 1 USD = 1.30 CAD.
    - This means you will now pay 30 USD = 39 CAD for the Shippo label (+ the Shippo label cost, if applicable).
    - In this case, you are losing 3 CAD in the shipping (+ the Shippo label cost, if applicable). This might not seem much, but over time (or if you have a high volume store) this expense can add up.
    - If you had added an exchange rate buffer of 10%, you would have charged the buyer 33 USD = 39.60 CAD and therefore would not have lost any money on this transaction.

Note: Even if this field is enabled, the buffer will only be applied if you have purchased the _Exchange Rate Buffer_ add-on.

## Use Store Address if Vendor Missing

For stores with WCMp: 
- **Checked**: If the Vendor does not have an address, or if the product is sold by the admin, the plugin will use your WooCommerce store address.
- **Unchecked**: 
   - If the Vendor does not have an address, or if the product is sold by the admin, the plugin will not be able to calculate the shipping (because there is no _From_ address to use).
   - Buyers might see _No shipping options available_ in cart and checkout, and won't be able to check out
   - This can be useful for debugging purposes.

For simple (non-WCMp) stores: 
- **Checked**: The store's address will be used as the _From_ address when calculating shipping.
- **Unchecked**: 
     - This setting can be useful for debugging.
     - If used on your live site, buyers might see _No shipping options available_ message in cart and checkout, and won't be able to check out. 
