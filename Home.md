# Welcome to the jQuery Manager (WordPress plugin) wiki!
Plugin minimum requirements:
- WordPress 4.9 or higher
- PHP 5.6 or higher

## WordPress caching plugins
- This plugin supports [Autoptimize](https://wordpress.org/plugins/autoptimize/) out of the box
- We're working hard to enable automatic support for other plugins.

At the moment, if you use a caching plugin anything other than [Autoptimize](https://wordpress.org/plugins/autoptimize/) such as: [WP Fastest Cache](https://wordpress.org/plugins/wp-fastest-cache/), [WP Super Cache](https://wordpress.org/plugins/wp-super-cache/), [W3 Total Cache](https://wordpress.org/plugins/w3-total-cache/), [Comet Cache](https://wordpress.org/plugins/comet-cache/), [Cache Enabler](https://wordpress.org/plugins/cache-enabler/), [Hyper Cache](https://wordpress.org/plugins/hyper-cache/) or [LiteSpeed Cache](https://wordpress.org/plugins/litespeed-cache/) you will need to exclude this plugins jQuery version.

This path depends on which jQuery version you have activated, this could be:
- wp-content/plugins/jquery-manager/assets/js/jquery-3.4.1.min.js or
- wp-content/plugins/jquery-manager/assets/js/jquery-3.4.1.js or any other path, just check your debug information

