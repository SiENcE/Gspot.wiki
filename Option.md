A button, which, when clicked, sets parent.value to element.value.

Examples :

<code>Gspot:option()</code> renders a button of default size with no label and no value.

<code>Gspot:option('Option 1', {x = 128, y = 128}, parentgroup)</code> as above, but labelled "Option 1", using some default values, and positioned relative to element parentgroup. <code>parentgroup.value</code> will be set to <code>element.value</code> once the option is selected.