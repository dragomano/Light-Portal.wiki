## Plural forms

The Light Portal uses plural forms to output some sentences.

For example, in English we have `1 day, 2 days, 10 days` (two forms):

**/Themes/default/languages/LightPortal/.english.php**:

`$txt['lp_days_set'] = 'day, days';`

In Russian, it will be `1 день, 2 дня, 10 дней` (three forms):

**/Themes/default/languages/LightPortal/.russian.php**:

`$txt['lp_days_set'] = 'день, дня, дней';`

In Turkish, it will be `1 gün, 2 gün, 10 gün` (single form!):

**/Themes/default/languages/LightPortal/.turkish.php**:

`$txt['lp_days_set'] = 'gün';`

See **getText**() helper (in Helpers.php) for additional information.

## Remark
Please, do not translate array keys within language arrays!

## Plugin translations
Plugins may have own language strings. Look into /Sources/LightPortal/addons/**PluginName**/langs