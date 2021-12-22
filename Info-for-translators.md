## Plural forms

The Light Portal uses CLDR plural forms to output some sentences.

For example, English has 2 forms: `1 month, 2-10-1.5 months`:

File **/Themes/default/languages/LightPortal/.english.php**:

`$txt['lp_months_set'] = '{months, plural,
  {a month}
  {# months}
}';`

Polish has 4 forms `1 miesiąc, 2 miesiące, 10 miesięcy, 1.5 miesiąca`:

File **/Themes/default/languages/LightPortal/.polish.php**:

`$txt['lp_months_set'] = '{months, plural,
  {1 miesiąc}
  {# miesiące}
  {# miesięcy}
  {# miesiąca}
}';`

See [Language Plural Rules](https://unicode-org.github.io/cldr-staging/charts/37/supplemental/language_plural_rules.html) for additional information.

## Remark
Please, do not translate array keys within language arrays!

## Plugin translations
Plugins may have own language strings. Look into /Sources/LightPortal/addons/**PluginName**/langs