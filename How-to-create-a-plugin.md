1. Create a file <**PluginName**>.php in `/Sources/LightPortal/Plugins/**PluginName**` dir.
2. This file should contain <_PluginName_> class (see other plugins for example).
3. <_PluginName_> class should contain at least one hook from [the list of available hooks](https://dragomano.github.io/Light-Portal/plugins/all-hooks).

To implement any hook from the list, you should create a _public method_ in your <_AddonName_> class, with the name <**hookName**>:
```php
namespace Bugo\LightPortal\Plugins\PluginName;

use Bugo\LightPortal\Plugins\Plugin;

class PluginName extends Plugin
{
        public $type = 'plugin_type';

	public function init()
	{
		echo 'Hello World!';
	}
}
```
Save this code into `/Sources/LightPortal/Plugins/PluginName/PluginName.php` file, and then enable your plugin on _Portal settings -> Plugins area_.

Read [this article](https://dragomano.github.io/Light-Portal/plugins/create-new) to get more info.

Just try it out now. It's very easy ;)