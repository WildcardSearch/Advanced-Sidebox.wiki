An important part of this project for me is extensibility. There are multiple ways to extend Advanced Sidebox. If you feel that there is a better way, or that a hook is needed, feel free to start an issue or fork this repository. I will happily add a hook for someone if I can see the need.

As you read these methods, it will start to get a little redundant, but in the spirit of being thorough I will list them all just the same.

Add-on modules help allow ASB to function more efficiently when working with various side box types and also allow the plugin to be extended by third party developers. I'll try to detail the process of creating a module here. Look for some example modules soon.

##Minimum Requirements

For a module to be accepted by Advanced Sidebox as a valid add-on, it must meet these criteria:

1. A file must exist in the modules directory (inc/plugins/asb/modules) named `example.php` *and*
2. This file must be a valid PHP file *and*
3. This file must contain two functions: `asb_example_info` and `asb_example_build_template`

**replace `example` with the base_name for your module**

If everything is in order, Advanced Sidebox will attempt to load this add-on.

##Module Info

The info function only allows the admin to see your box type and use it. You still need to tell it what to display. (Keep in mind that we are still using the `example` base-name from the previous example).

###Minimum Info

In the `_info()` function you will need to name and optionally describe your module and define its type.

```php
function asb_example_info()
{
	return array(
		"title" => 'Your Title Here',
		"description" => 'A description here',
		"version" =>	'1',
		"wrap_content" => true,
		"compatibility" => '2.1',
	);
}
```

* `title` - (string) - serves as the default title for side boxes created with this add-on
* `description` - (string) - is used in the module manager info
* `version` - (string) - required to maintain module upgrades
* `wrap_content` - (bool) - false to produce a side box without the default table and expander, true (default) to allow ASB to wrap the side box in a default tborder class table structure
* `compatibility` - (string) - since 2.1 distinguishes between earlier modules that are no longer compatible with this plugin.

###Optional Info

* `settings` - (array) an unindexed array of MyBB standard ACP setting definitions
* `templates` - (array) an unindexed array of MyBB standard ACP template definitions
* `xmlhttp` - (bool) true to add the ability of AJAX refresh to the module (requires `_xmlhttp()` function)
* `discarded_templates` - (array) - for module upgrades that remove previously used templates, an array of the template names

##Template Building

Each ASB module must also contain a `_build_template()` function. This is the main function used to display the add-on module's side box content. In some cases, there is another function to produce the content and the `_build_template()` function simply retrieves it from that function so that `_xmlhttp()` can share the functions return and save coding.

###Example Of Build Function

This is an example of a simple module's `_build_template()` function (staying with the `example` base name):

```php
function asb_example_build_template($args)
{
	// retrieve side box box settings
	extract($args);

	// don't forget to declare your variable! will not work without this
	global $$template_var;

	// create the markup and store it in our template variable
	$$template_var = <<<EOF
	<tr>
		<td class="trow1">Same from either side.</td>
	</tr>
EOF;
}
```

###Retrieving The Module Settings

In the previous example, I included the standard `extract()` I use to retrieve the add-on module's particular settings for reference only-- in that given example it is unnecessarily complicated. The contents of the entire function could have been simplified to this:

```php
global $$args['template_var'];
$$args['template_var'] = 'Content';
```

However when using more than one of the parameters passed in `$args`, I find that it is easier to follow the code when each variable is stored locally in a readable manner (ie. `$template_var` and `$settings`)

####Module Arguments

* `$settings` - (array) - used when the add-on module has individual settings, passes an associative array of add-on settings
* `$template_var` - (string) - is the encode base name of the add-on module use to create the unique template variable for each box
* `$width` - (int) - side box columns (left/right) can have different widths so this value is provided to better size content based on the different value. The appropriate value for the side box's position will be passed
* `script` - (string) - the original location the side box was displayed on with environment parameters-- useful for XMLHTTP routines that redirect

###Globalizing The Template Variables

In order for the main implementation of the current script's hook to use the content of a module, the template variable (encoded with some of the side box using your module's properties and some of the properties of your module) must be globalized. Using Variable Variables (thanks @euantor) we can do that with the information passed to the module's `_build_template()` function (as in the example code above).

###Storing your content

After the content has been produced and is ready to store for ASB to use, you simply need to assign that content to the global variable whose name is stored in `$args['template_var']`. This can be done directly, but is more often done using a template and the `eval()` function:

```php
$template_var = $args['template_var'];
global $template_var, $templates;

eval("\$template_var = \"" . $templates->get('template_name') . "\";");
```

For a simple example of the basics, look here: https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/simple_example.php

##Using Settings

Define a setting in the `_info()` function of your module and the value admin stores for that setting will be available in your module by accessing `$args['settings']['setting_name']` (where `setting_name` is the name you supplied when defining the setting in the `_info()` function)

```php
function asb_example_info()
{
	return array(
		"title" => 'Your Title Here',
		"description" => 'A description here',
		"version" =>	'1',
		"compatibility" => '2.1',
		"wrap_content" => true,
		"settings" => array(
			"setting_name" => array(
				"sid" => "NULL",
				"name" => "setting_name",
				"title" => 'Setting Name',
				"description" => 'setting description',
				"optionscode" => "text",
				"value" => 'default value'
			)
		)
	);
}

function asb_example_build_template($args)
{
	extract($args);
	global $$template_var;
	$$template_var = $settings['setting_name'];
	return true;
}
```

The above module would use the setting text entered by admin as the side box content. Not very useful but just for illustration.

For a slightly more polished version, look here: https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/setting_example.php

##Using Templates

Templates are essential to making your module more versatile for admins. The templates defined by your plugin are created in the Advanced Sidebox template group tracked for each theme and will allow each user to customize your side box's output for their needs.

To use templates, simply define them in your module's `_info()` function and then use them in the `_build_template()` function to defined content:

```php
function asb_example_info()
{
	return array(
		"title" => 'Your Title Here',
		"description" => 'A description here',
		"version" =>	'1',
		"compatibility" => '2.1',
		"wrap_content" => true,
		"templates" => array(
			array(
				"title" => 'asb_template_name',
				"template" => <<<EOF
				<tr>
				<td class="trow1">Some content.</td>
				</tr>
				<tr>
				<td class="trow2">{\\$a_variable}</td>
				</tr>
EOF
			)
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

The above example is a very simple picture of what templates can do. For a slightly clearer picture, look here: https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/template_example.php

##Using AJAX Refresh

ASB is constructed so that modules only need to provide a few basic parts of the actual AJAX routines. To make your module AJAX-ready, you won't need to worry about the JS side of things at all. In fact, in all of the default modules, I've created an intermediary function that produces the content and is shared by both the `_build_template()` function and the `_xmlhttp()` function.

###Enabling AJAX Refresh

In your module's `_info()` function, add the `xmlhttp` setting with a value of (bool) true:

```php
function asb_example_info()
{
	return array(
		"title" => 'Your Title Here',
		"description" => 'A description here',
		"version" =>	'1',
		"compatibility" => '2.1',
		"wrap_content" => true,
		"xmlhttp" => true
	);
}
```

###Creating the XMLHTTP Function

The `_xmlhttp()` function is much like the `_build_template()` function. It receives its arguments in the same way, but it receives a slightly different set of info and rather than `eval()`ing the output, it needs to return it.

###The Benefits of An Intermediary Function

The `_build_template()` function and the `_xmlhttp()` function both need the same information, one must `eval()` the data so that ASB can access it globally and display it; the other must be return to an AJAX routine which will validate and display it. So, it makes good sense to create a function to build the add-on module's content and then simple call it from both functions:

```php
function asb_example_build_template($args)
{
	// retrieve side box box settings
	extract($args);

	global $$template_var;
	$$template_var = asb_example_get_content();
	return true;
}

function asb_example_xmlhttp($args)
{
	// retrieve side box box settings
	extract($args);

	$content = asb_example_get_content();
	if($content)
	{
		return $content;
	}
	return 'nochange';
}

function asb_example_get_content()
{
	// get the content here, may need to be passed settings and/or width arguments
}
```

###The XMLHTTP Arguments

The `$args` variable is an array the translate to these variables:

* `$settings` - (array) - used when the add-on module has individual settings, passes an associative array of add-on settings
* `$dateline` - (string) - the UNIX date stamp when the side box was last updated or checked for an update
* `$width` - (int) - side box columns (left/right) can have different widths so this value is provided to better size content based on the different value. The appropriate value for the side box's position will be passed

###The XMLHTTP Settings

The final requirement of an AJAX-ready module is that is has a setting to adjust the refresh rate-- if that setting doesn't exist or is set to 0 by admin (or by default) then refresh will not occur. In the `_info()` function, add a setting for XMLHTTP like this:

```php
function asb_example_info()
{
	global $lang;

	if(!$lang->asb_addon)
	{
		$lang->load('asb_addon');
	}

	return array(
		"title" => 'Your Title Here',
		"description" => 'A description here',
		"version" =>	'1',
		"compatibility" => '2.1',
		"wrap_content" => true,
		"xmlhttp" => true,
		"settings" => array(
			"xmlhttp_on" => array(
				"sid" => "NULL",
				"name" => "xmlhttp_on",
				"title" => $lang->asb_xmlhttp_on_title,
				"description" => $lang->asb_xmlhttp_on_description,
				"optionscode" => "text",
				"value" => '0'
			)
		)
	);
}
```

It is important to note both that we must globalize `$lang` and load the `asb_addon` language pack and also that the `asb_xmlhttp_on_title` and `asb_xmlhttp_on_description` language variables are shared by all AJAX-ready modules-- so no need to recreate them and everything can remain consistent.

###The Return Value

As I've mentioned, the `_xmlhttp()` function returns the contents of the side box, but if there is no content, the module should return `nochange` as its value to signal that nothing needs to be updated.

This is in place to allow you to do some less intensive checking before you attempt to build the same content after each refresh. For example, the latest threads module can check the `dateline` argument against a quick query for the latest thread that was posted and quickly determine if anything new has been posted. If so, then call the intermediary function; if not, return `nochange`.

Once you have all of these things in place your module is now AJAX-ready. Just create an instance, set a valid refresh rate and then watch it work. :smile:

For a working version, look here: https://github.com/Advanced-Sidebox/Examples/blob/master/Upload/inc/plugins/asb/modules/ajax_example.php

##Validation Check

At the beginning of your module file, use this code to make sure that the file is being required by a valid MyBB instance and that Advanced Sidebox is active.

```php
if(!defined("IN_ASB") || !defined('IN_MYBB'))
{
	die('You are not allowed to directly access this resource.');
}
```
