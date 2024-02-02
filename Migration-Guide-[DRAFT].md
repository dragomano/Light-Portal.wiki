SMF 3.0 uses locales instead of language names, so, if you want to migrate block/page titles during upgrade from 2.1 to 3.0, follow this guide.

- Make export of your blocks and pages.
- Then open xml file in VSCode/Notepad++, and replace all language names in according [this map](https://github.com/SimpleMachines/SMF/blob/e52975bc9a7ae0858e29df81900357ed6a49f53b/Sources/Lang.php#L51):

```php
  "english"       => "en_US",
  "russian"       => "ru_RU",
  "italian"       => "it_IT",
  "greek"         => "el_GR",
  "spanish_es"    => "es_ES",
  "spanish_latin" => "es_419",
  "turkish"       => "tr_TR",
  "german"        => "de_DE", etc.
```

- Save changes now.
- Next, truncate (do NOT remove) {your_prefix}lp_titles table in the database.
Finally, import your modified xml files back.