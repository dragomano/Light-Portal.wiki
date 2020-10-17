1. Create a file <**AddonName**>.php in `/Sources/LightPortal/addons/**AddonName**` dir.
2. This file should contain <_AddonName_> class (see other addons for example).
3. <_AddonName_> class should contain at least one hook from [the list of available hooks](https://github.com/dragomano/Light-Portal/wiki/Available-hooks).

To implement any hook from the list, you should create a _public static method_ in your <_AddonName_> class, with the name <**hookName**>. For example, if your addon has one file:
```php
namespace Bugo\LightPortal\Addons\AddonName;

class AddonName
{
        // Possible values: block, editor, comment, parser, article, frontpage, other
        public static $addon_type = 'addon_type';

	public static function init()
	{
		// your code
	}
}
```
Save this code into `/Sources/LightPortal/addons/AddonName/AddonName.php` file, clear cache, and then enable your addon on Portal settings -> Plugins area.

Just try it out now. It's very easy ;)