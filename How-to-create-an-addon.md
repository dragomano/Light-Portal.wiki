1. Create a file <**AddonName**>.php in `/Sources/LightPortal/addons` dir.
2. This file should contain <_AddonName_> class (see other addons for example).
3. You can use various hooks for your addons:
    * 'init' - can use for adding your own $txt variables, loading scripts and styles
    * 'blockOptions' - uses for adding your block parameters
    * 'pageOptions' - uses for adding your page parameters
    * 'prepareEditor' - uses for adding any code on block/page editing area
    * 'validateBlockData' - uses for adding your own validating data when block adding/edition
    * 'validatePageData' - uses for adding your own validating data when page adding/edition
    * 'prepareBlockFields' - uses for adding custom fields to the block post area
    * 'preparePageFields' - uses for adding custom fields to the page post area
    * 'parseContent' - uses for parsing content of custom block/page types
    * 'prepareContent' - uses for adding custom content of your addon
    * 'addSettings' - uses for adding your own settings to the portal setting area
    * 'credits' - uses for adding copyrights of used libraries/scripts, etc.

To implement any hook from the list, you should create a _public static method_ in your <_AddonName_> class, with the name <**hookName**>. For example, if your addon has one file:
```php
namespace Bugo\LightPortal\Addons;

class AddonName
{
	public static function init()
	{
		global $txt;

		$txt['lp_page_types']['md'] = 'Markdown';
	}
}
```
Save this code into `/Sources/LightPortal/AddonName.php` file and clear cache.

If your addon has more than one file, you should save your code into `/Sources/LightPortal/AddonName/AddonName.php` file and use such a namespace: `namespace Bugo\LightPortal\Addons\AddonName;` in your class.

Just try. It's very easy ;)