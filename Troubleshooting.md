###1. Buttons
*(related issues: [#55](https://github.com/yanickrochon/jquery.uix.multiselect/issues/55))*

The buttons do no render correctly.

1. If using [Twitter Bootstrap](http://twitter.github.io/bootstrap/), use this code to revert the UI buttons into jQuery UI's :
    
    ```javascript
    if ($.fn.button.noConflict != undefined) {
        $.fn.button.noConflict();
    }
    ```