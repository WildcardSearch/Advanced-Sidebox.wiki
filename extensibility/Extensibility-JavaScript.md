![ASB Logo](images/asb_logo_320.png)

This document is designed to explain the concepts of using external JavaScript with an Advanced Sidebox addon module. For further details, view the entire list of extensibility documents: [Extensibility Docs](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility)

## Using JavaScript

In order to use external JavaScript on pages on which your module's side boxes display on, you simply need to set the `scripts` property in your module's info function:

```php
function asb_javascript_example_info()
{
	return array(
		"title" => 'Javascript Example',
		[...]
		"scripts" => array(
			'javascript_example',
		),
	);
}
```

The script must exist and be placed in `./jscripts/asb`. The base name given in the info function will have the `.js` extension appended to the actual file.

The above module would use the external JavaScript to alert the user inanely. For a complete example, look here: [Simple Javascript Example](https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/javascript_example.php)

## Next Topic

[Using Settings Peekers](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility-Peekers)
