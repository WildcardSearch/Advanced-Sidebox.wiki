An important part of this project for me is extensibility.

## Ways To Integrate

There are multiple ways to extend Advanced Sidebox. If you feel that there is a better way, or that a hook is needed, feel free to start an issue or fork this repository. I will happily add a hook for someone if I can see the need.

As you read these methods, it will start to get a little redundant, but in the spirit of being thorough I will list them all just the same.

### Simple Modules

Modules work very similar to plugins with the exception that there aren't separate 'activation' and 'install' functions. Simple modules are automatically active when the files are copied and all criteria are met; complex modules require installation first.

For a module to be accepted by Advanced Sidebox as a **Simple** add-on, it must meet these criteria:

1. The files must be placed in `inc/plugins/adv_sidebox/modules/module_name`, replacing `module_name` with your template variable base. For instance, if I wanted to make a box called *New Movie Trailers*, my template variable might be called `movie_trailers`. So the module name would be `movie_trailers` and the template variable would be `{$movie_trailers}` . . .

2. A file must exist in this directory name `sidebox_meta.php` **and**
3. This file must be a valid PHP file **and**
4. This file must contain two functions: `module_name_box_type` and `module_name_build_template`

If everything is in order, Advanced Sidebox will attempt to load this add-on.

The contents of `__box_type` should follow this pattern

In the interest of brevity I have removed all the comments from this code as it is identical to the previous example.

### Plugins

There are only two steps to this method.

1. hook into `adv_sidebox_box_types` to add your custom template variable:

```php

// If adv_sidebox isn't detected no need to hook
if(defined("ADV_SIDEBOX"))
{
	$plugins->add_hook("adv_sidebox_box_types", "example_box_types");
}

/*
 * This function will hook into acp_functions.php once to add this new box_type into the select for edit and then again to get the description when displaying all boxes
 */
function example_box_types(&$box_types)
{
	// just add your template variable to the $box_types array
	$box_types['{$example}'] = 'Example';
}

```

2. Hook into `adv_sidebox_output_end` to define your template variable:

```php

if(defined("ADV_SIDEBOX"))
{
	$plugins->add_hook("adv_sidebox_output_end", "example_box_build_template");
}

// this function is called when it is time to display your box
function example_box_build_template(&$box_types)
{
	// don't forget to declare your variable! will not work without this
	global $example;
	
	/*
	 * check if the custom box type has been used by admin
	 * this is important because if the box hasn't been used it would be a waste to go any further
	*/
	if($box_types['{$example}'])
	{
		/*
		 * using a string requires that you flip the script and use single quotes, or just use double quotes and double-escape them.
		 */
		$template = '<table border=\"0\" cellspacing=\"{$theme[\'borderwidth\']}\" cellpadding=\"{$theme[\'tablespace\']}\" class=\"tborder\"><tr><td class=\"thead\"><strong>Hello World</strong></td></tr><tr><td class=\"trow1\">{$hello_world}</td></tr></table><br />';
		
		// set any variables in your template (or string as in this case) here just before the eval
		$hello_world = "Hello world";
		
		// then eval your variable and it will show up :)
		eval("\$example = \"" . $template . "\";");
	}
}

```

That plugin (without an info function) will display a custom sidebox, albeit a very sparse box.