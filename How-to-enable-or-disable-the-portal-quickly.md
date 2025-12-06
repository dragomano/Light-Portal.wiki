Create a file `toggle_portal.php` in your forum root:

```php
<?php declare(strict_types=1);

require_once __DIR__ . '/SSI.php';

$target = '$sourcedir/LightPortal/app.php';
$hook = 'integrate_pre_include1';
$current = $modSettings[$hook] ?? '';

if (str_contains($current, $target)) {
	$newData = str_replace($target, '', $current);
	$newData = str_replace(',,', ',', $newData);
	$newValue = trim($newData, ',');
} else {
	$newValue = $current . ',' . $target;
}

updateSettings([$hook => $newValue]);
```

Run this file via your browser: `https://your_forum_url/toggle_portal.php';