![ASB Logo](images/asb_logo_320.png)

This document is designed to explain the concepts of enabling AJAX refresh in an Advanced Sidebox addon module. For further details, view the entire list of extensibility documents: [Extensibility Docs](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility)

## Using AJAX Refresh

ASB is constructed so that modules only need to set a module property to take advantage of the AJAX refresh features.

### Enabling AJAX Refresh

In your module's `_info()` function, add the `xmlhttp` setting with a value of (bool) true:

```php
function asb_example_info()
{
	return array(
		'title' => 'XMLHTTP Example',
		[...]
		'xmlhttp' => true,
	);
}
```

...and you're done. Since 4.0, all of the work is done internally. :smile:

For a working version, look here: [AJAX Example](https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/ajax_example.php)

## Next Topic

[Using JavaScript](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility-JavaScript)
