![ASB Logo](images/asb_logo_320.png)

This document is designed to explain the concepts of using templates with an Advanced Sidebox addon module. For further details, view the entire list of extensibility documents: [Extensibility Docs](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility)

## Using Templates

Templates are essential to making your module more versatile for admins. The templates defined by your plugin are created in the Advanced Sidebox template group tracked for each theme and will allow each user to customize your side box's output for their needs.

To use templates, simply define them in your module's `_info()` function and then use them in the `_build_template()` function to defined content:

```php
function asb_example_info()
{
	return array(
		"title" => 'Template Example',
		[...]
		"templates" => array(
			array(
				"title" => 'asb_template_name',
				"template" => <<<EOF
				<tr><td class="trow1">Some content.</td></tr>
				<tr><td class="trow2">{\$a_variable}</td></tr>
EOF
			),
		)
	);
}

function asb_example_build_template($args)
{
	extract($args);
	global $$template_var, $templates;
	$a_variable = 'some value';
	eval("\$" . $template_var . " = \"" . $templates->get('asb_template_name') . "\";");
	return true;
}
```

The above example is a very simple picture of what templates can do. For a slightly clearer picture, look here: [Simple Template Example](https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/template_example.php)

**It is important to note that when developing addon modules, you must increment the version of the module in order for template changes to take effect.** When in a testing environment, take note of the current version, increment it according to your versioning system, and each time you make an edit, increment it again. Each time ASB encounters a module with a cached version that is lower than the current version, all templates and settings will be updated.

When moving to the release phase. Reset the version number to one point past the original version or leave it incremented-- whichever you prefer.

## Next Topic

[Using AJAX Refresh](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility-AJAX)
