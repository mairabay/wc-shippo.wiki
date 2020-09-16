# Troubleshooting
Here are some of the problems you might encounter when using the plugin:
1. [Shipping missing at cart or checkout](#shipping-missing-at-cart-or-checkout): My buyers don't see the shipping quote or they see _no shipping options were found_ in the cart or during checkout.

## Shipping Missing At Cart Or Checkout
If your buyers don't see the shipping quote or they see a message that says _no shipping options were found_ in the cart or during checkout, there are a few reasons why this may be happening:
1. The plugin is not configured correctly.
    1. Make sure you have followed all the steps in the [Installation Guide](https://github.com/mairabay/wc-shippo/wiki/Installation).
    2. If you are still not sure, [check the log files](#how-to-check-log-files) to see if there are any errors.
2. Your plan has expired or some other plan error. You can [check the log files](#how-to-check-log-files) to see if there are any errors.
3. There was some error in the connection between the plugin and the backend app that gets the shipping quote. You can [check the log files](#how-to-check-log-files) to see if there are any errors.

## How To Check Log Files
Here is how you can check the log files:
1. Go into your Wordpress admin page
2. Click on _WooCommerce_ / _Status_ / _Logs_
3. In the drop-down, select to view the _wc-shippo_ log with the date in which the error occurred.

The log file should show what the error is. Most error messages are pretty clear and should make it fairly obvious what you need to fix. But if you still need help understanding, or think you have found a bug, please check the plugin forum and the issue list [here](https://github.com/mairabay/wc-shippo/issues). If your problem is not there, you can create a new post in the forum.