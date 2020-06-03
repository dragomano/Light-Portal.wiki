## Plural forms

The Light Portal uses plural forms to output some sentences.

For example, in English we have `1 day, 2 days, 10 days` (2 forms):

**/Themes/default/languages/LightPortal/.english.php**:

`$txt['lp_days_set'] = array('day','days');`

In Russian, it will be `1 день, 2 дня, 10 дней` (3 forms):

**/Themes/default/languages/LightPortal/.russian.php**:

`$txt['lp_days_set'] = array('день','дня','дней');`

In Turkish, it will be `1 gün, 2 gün, 10 gün` (1 form!):

**/Themes/default/languages/LightPortal/.turkish.php**:

`$txt['lp_days_set'] = 'gün';`

See [getCorrectDeclension method](https://dragomano.github.io/Light-Portal/source-class-Bugo.LightPortal.Helpers.html#116-190) for additional information.

## Remark
Please, do not translate array keys (in language files)!