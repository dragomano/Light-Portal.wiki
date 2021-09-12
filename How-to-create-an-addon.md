1. Create a file <**AddonName**>.php in `/Sources/LightPortal/addons/**AddonName**` dir.
2. This file should contain <_AddonName_> class (see other addons for example).
3. <_AddonName_> class should contain at least one hook from [the list of available hooks](https://dragomano.github.io/Light-Portal/#/plugins/all_hooks).

To implement any hook from the list, you should create a _public method_ in your <_AddonName_> class, with the name <**hookName**>:
```php
namespace Bugo\LightPortal\Addons\AddonName;

use Bugo\LightPortal\Addons\Plugin;

class AddonName extends Plugin
{
        // Possible values: block, editor, comment, parser, article, frontpage, impex, other
        public $type = 'addon_type';

	public function init()
	{
		// your code
	}
}
```
Save this code into `/Sources/LightPortal/addons/AddonName/AddonName.php` file, clear cache, and then enable your addon on _Portal settings -> Plugins area_.

Read [this article](https://dragomano.github.io/Light-Portal/#/plugins/create_new) to get more info.

Just try it out now. It's very easy ;)