An important part of this project for me is extensibility.

## Ways To Integrate

There are multiple ways to extend Advanced Sidebox. If you feel that there is a better way, or that a hook is needed, feel free to start an issue or fork this repository. I will happily add a hook for someone if I can see the need.

As you read these methods, it will start to get a little redundant, but in the spirit of being thorough I will list them all just the same.

### Modules

Modules work very similar to plugins with the exception that there aren't separate 'activation' and 'install' functions. Simple modules are automatically active when the files are copied and all criteria are met; complex modules require installation first.

#### Simple Modules

For a module to be accepted by Advanced Sidebox as a **Simple** add-on, it must meet these criteria:

1. The files must be placed in `inc/plugins/adv_sidebox/modules/module_name`, replacing `module_name` with your template variable base. For instance, if I wanted to make a box called *New Movie Trailers*, my template variable might be called `movie_trailers`. So the module name would be `movie_trailers` and the template variable would be `{$movie_trailers}` . . .

2. A file must exist in this directory name `adv_sidebox_module.php` **and**
3. This file must be a valid PHP file **and**
4. This file must contain two functions: `module_name_asb_info` and `module_name_asb_build_template` **and**
5. There must **not** be a function named `module_name_asb_is_installed` or it will be assumed to require installation.

If everything is in order, Advanced Sidebox will attempt to load this add-on.

##### The Info

In the `_asb_info` function you will need to name and optionally describe your sidebox and define its type.

```php
function example_asb_info()
{
	return array
	(
		"name"				=>	'Example Box',
		"description"			=>	'A simple box to illustrate extending Advanced Sideboxes',
		"stereo"			=>	false
	);
}
```

The `description` is used in the module manager only.

The `stereo` option may seem a little confusing at first. Each sidebox can be placed or either side of the forum (or on both sides simultaneously. There are separate width controls for left and right sideboxes and with normal content that is fine because the box with contain the content whatever size.

But what if a developer wanted to create a sidebox that re-sized images in tandem with the sidebox width setting? Since boxes can be displayed on either side (and your module doesn't know which side it will be displayed on) a mono box cannot suffice.

When creating a stereo box, your template variable will be 'split' into two channels: `module_name_l` and `module_name_r` and your `_asb_build_template` routine will need to eval those variables if the `stereo` option is set to true.

##### Mono Boxes

The info function only allows the admin to see your box type and use it. You still need to tell it what to display. (Keep in mind that we are still using the `example` base-name from the previous example).

For a mono box, use this pattern:

```php
function example_asb_build_template()
{
	// don't forget to declare your variable! will not work without this
	global $example;
	
	$template = '<table border=\\"0\\" cellspacing=\\"{$theme[\\'borderwidth\\']}\\" cellpadding=\\"{$theme[\\'tablespace\\']}\\" class=\\"tborder\\"><tr><td class=\\"thead\\"><strong>Hello World Mono</strong></td></tr><tr><td class=\\"trow1\\">{$hello_world}</td></tr></table><br />';
	
	// set any variables in your template (or string as in this case) here just before the eval
	$hello_world = "Same from either side.";
	
	eval("\\$example = \\"" . $template . "\\";");
}
```

##### Stereo

For a stereo box, use this modified version: **note:** the info would need to reflect that this is stereo box for this code to work.

```php
function example_asb_build_template()
{
	// don't forget to declare your variables! will not work without this
	global $example_l, $example_r, $theme;
	
	$template = '<table border=\\"0\\" cellspacing=\\"{$theme[\\'borderwidth\\']}\\" cellpadding=\\"{$theme[\\'tablespace\\']}\\" class=\\"tborder\\"><tr><td class=\\"thead\\"><strong>Hello World Stereo</strong></td></tr><tr><td class=\\"trow1\\">{$hello_world}</td></tr></table><br />';
	
	// set any variables in your template (or string as in this case) here just before the eval
	$hello_world = "Different content on the left";
	
	// then eval your variable and it will show up :)
	eval("\\$example_l = \\"" . $template . "\\";");
	
	// set any variables in your template (or string as in this case) here just before the eval
	$hello_world = "Different content on the right";
	
	eval("\\$example_r = \\"" . $template . "\\";");
}
```

#### Complex Modules

'Complex' may be a little bit of a stretch, but these modules don't auto-activate which means they make some sort of changes (settings, templates, etc.) that are required for them to work. Any module containing an `_asb_is_installed` function is considered a complex module.

If the `_asb_is_installed` function exists, but no `_asb_install` function is found then the module will **not** be installed.

##### Install Check

`_asb_is_installed` uses the same methods of a MyBB plugin to check for the changes your plugin makes. Return true if installed, false if not.

##### Install

There are no certain rules for this function other than being named appropriately: `module_name_asb_install`. Install your module's settings, templates, style sheets, etc here.

##### Uninstall

Same as above, must be named correctly: `module_name_asb_uninstall` and clean up after your module!

#### Plugins

There are only two steps to this method.

1. hook into `adv_sidebox_box_types` to add your custom template variable:

```php
/*
 * This function will hook into acp_functions.php once to add this new box_type into the select for edit and then again to get the description when displaying all boxes
 */
function example_asb_box_types(&$box_types)
{
	// just add your template variable to the $box_types array
	$box_types['example'] = 'Example';
}
```

2. Hook into `adv_sidebox_output_end` to define your template variable:

```php
// this function is called when it is time to display your box
function example_build_asb_template(&$box_types)
{
	// don't forget to declare your variable! will not work without this
	global $example;
	
	// then eval your variable and it will show up :)
	eval("\\$example = \\"" . "Hello world" . "\\";");
}
```

That plugin (with an info function) will display a custom sidebox, albeit a very sparse box.

#### Things To Check

Use this code to make sure Advanced Sidebox is active.

```php
if(defined("ADV_SIDEBOX"))
{
	// add hooks here
}
```