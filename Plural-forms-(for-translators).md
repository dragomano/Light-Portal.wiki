The Light Portal uses plural forms to output some sentences.

For example, in English we have `1 day, 2 days, 10 days`:

**/Themes/default/languages/LightPortal/.english.php**:

`$txt['lp_days_set'] = array('day','days');`

In Russian, it will be `1 день, 2 дня, 10 дней`:

**/Themes/default/languages/LightPortal/.russian.php**:

`$txt['lp_days_set'] = array('день','дня','дней');`

See [getCorrectDeclension method](https://dragomano.github.io/Light-Portal/source-class-Bugo.LightPortal.Helpers.html#116-190) for additional information.