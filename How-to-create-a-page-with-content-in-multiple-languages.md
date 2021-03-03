* Activate "Enable user-selectable language support" option in your SMF settings (_Configuration => Languages => Settings_)
* Create a portal page of PHP type
* Enter titles in multiple languages
* Enter a content like this:
```php
<?php

global $user_info;

if ($user_info['language'] == 'french') {
   echo 'French translation';
} elseif ($user_info['language'] == 'spanish') {
   echo 'Spanish translation';
} else {
   echo 'Your original text';
}

?>
```