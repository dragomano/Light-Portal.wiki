* Activate "Enable user-selectable language support" option in your SMF settings (_Configuration => Languages => Settings_)

## Option 1
* Create a portal page of PHP type
* Enter titles in multiple languages
* Enter a content like this:
```php
<?php

use Bugo\Compat\User;

if (User::$info['language'] === 'french') {
   echo 'French translation';
} elseif (User::$info['language'] === 'spanish') {
   echo 'Spanish translation';
} else {
   echo 'Your original text';
}

?>
```

## Option 2
* Install [Show Specified Language](https://custom.simplemachines.org/index.php?mod=4103) modification
* Create a portal page of BBCode type
* Enter titles in multiple languages
* Enter a content like this:
```bbcode
[language=english]Hi all![/language]
[language=spanish]Hola, esta es una prueba[/language]
```