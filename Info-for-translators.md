## Plural forms

The Light Portal uses CLDR plural forms to output some sentences.

For example, English has 2 forms: `1 month, 2-10-1.5 months`:

File **/Themes/default/languages/LightPortal/.english.php**:

`$txt['lp_months_set'] = '{months, plural, one {a month} other {# months}}';`

Spanish also has 2 forms: `1 mes, 2-10-1.5 meses`:

File **/Themes/default/languages/LightPortal/.spanish_es.php**:

`$txt['lp_months_set'] = '{months, plural, one {un mes} other {# meses}}';`

Polish has 4 forms `1 miesiąc, 2 miesiące, 10 miesięcy, 1.5 miesiąca`:

File **/Themes/default/languages/LightPortal/.polish.php**:

`$txt['lp_months_set'] = '{months, plural, one {1 miesiąc} few {# miesiące} many {# miesięcy} other {# miesiąca}}';`

See [Language Plural Rules](https://unicode-org.github.io/cldr-staging/charts/37/supplemental/language_plural_rules.html) for additional information.

In Crowdin, to translate such strings, you should copy the source string, then translate words in angle brackets `{}`:
![](https://user-images.githubusercontent.com/229402/147211318-2b6b8e3c-aa6c-433a-86ae-2df331997e1f.png)

## Remark
Please, do not translate array keys within language arrays!

## Plugin translations
Plugins may have own language strings. Look into /Sources/LightPortal/addons/**PluginName**/langs