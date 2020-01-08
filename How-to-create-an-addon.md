# Creating the portal addon
1. Create a file <**AddonName**>.php in `/Sources/LightPortal/addons` dir.
2. This file should contain <_AddonName_> class (see other addons for example).
3. You can use various hooks for your addons:
    * 'lang' - can use for adding your own $txt variables, loading scripts and styles
    * 'blockOptions' - uses for adding your block parameters
    * 'prepareEditor' - uses for adding any code on block/page editing area
    * 'validateBlockData' - uses for adding your own validating data on block adding/edition
    * 'prepareBlockFields' - uses for adding custom fields of your addon
    * 'parseContent' - uses for parsing content of custom block/page types
    * 'prepareContent' - uses for adding custom content of your addon
    * 'credits' - uses for adding copyrights of used libraries/scripts, etc.

To implement any hook from the list, you should create a public static method in your <AddonName> class, with the name <hookName>. For example:
```
class AddonName
{
    public static lang()
    {
        // your code
    }
}
```

Just try. It's very easy ;)