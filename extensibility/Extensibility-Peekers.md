![ASB Logo](images/asb_logo_320.png)

This document is designed to explain the concepts of using JavaScript peekers in the settings of an Advanced Sidebox addon module. For further details, view the entire list of extensibility documents: [Extensibility Docs](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility)

## Peekers

Peekers are a convention used in the MyBB ACP to control the visibility of one or more settings based on the value of a controller element. For example, if you had a setting that did absolutely nothing if another boolean setting was false then there would be no point in showing it to the user. In fact, it might confuse them and cause invalid bug reports.

## Using Peekers

In order to allow developers to output peeker JavaScript, the API has been extended with the `settings_load` function was added

```php
function asb_peeker_example_settings_load()
{
	echo <<<EOF

	<script type="text/javascript">
	new Peeker($('.setting_first_setting'), $('#setting_second_setting'), /1/, true);
	</script>
EOF;
}
```

For a working example, look here: [Simple Peeker Example](https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/peeker_example.php)

## Next Topic

[Serializing Settings](https://github.com/WildcardSearch/Advanced-Sidebox/wiki/Extensibility-Serialization)
