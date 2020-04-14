1. Create a file <**AddonName**>.php in `/Sources/LightPortal/addons` dir.
2. This file should contain <_AddonName_> class (see other addons for example).
3. <_AddonName_> class should contain at least one hook from [the list of available hooks](https://github.com/dragomano/Light-Portal/wiki/Available-hooks).

To implement any hook from the list, you should create a _public static method_ in your <_AddonName_> class, with the name <**hookName**>. For example, if your addon has one file:
```php
namespace Bugo\LightPortal\Addons;

class AddonName
{
        // Possible values: block, editor, comment, parser, article, compat
        public static $addon_type = 'addon_type';

	public static function init()
	{
		// your code
	}
}
```
Save this code into `/Sources/LightPortal/AddonName.php` file and clear cache.

If your addon has more than one file, you should save your code into `/Sources/LightPortal/AddonName/AddonName.php` file and use such a namespace: `namespace Bugo\LightPortal\Addons\AddonName;` in your class.

Just try it out now. It's very easy ;)