* Install [SimpleSEF](https://github.com/dragomano/SimpleSEF)
* Create /Sources/SimpleSEF-Ext/portal/ssef_portal.php:
```php
<?php

/**
 * Class to handle changing ?action=portal;sa=tags;id={tag_id} and ?action=portal;sa=categories;id={category_id}
 *
 * @author Bugo
 * @website https://dragomano.ru/mods/light-portal
 * @action portal
 * @mod Light Portal
 */

class Portal
{
	private ?array $tags;

	private ?array $categories;

	private string $type = '';

	public function __construct()
	{
		global $smcFunc;

		if (($this->tags = cache_get_data('light_portal_sef_tags', 3600)) == null) {
			$request = $smcFunc['db_query']('', /** @lang text */ '
				SELECT tag_id, value
				FROM {db_prefix}lp_tags
				ORDER BY value',
				[]
			);

			while ($row = $smcFunc['db_fetch_assoc']($request))
				$this->tags[$row['tag_id']] = urlencode($smcFunc['strtolower']($row['value']));

			$smcFunc['db_free_result']($request);

			cache_put_data('light_portal_sef_tags', $this->tags, 3600);
		}

		if (($this->categories = cache_get_data('light_portal_sef_categories', 3600)) == null) {
			$request = $smcFunc['db_query']('', /** @lang text */ '
				SELECT category_id, name
				FROM {db_prefix}lp_categories
				ORDER BY name',
				[]
			);

			while ($row = $smcFunc['db_fetch_assoc']($request))
				$this->categories[$row['category_id']] = urlencode($smcFunc['strtolower']($row['name']));

			$smcFunc['db_free_result']($request);

			cache_put_data('light_portal_sef_categories', $this->categories, 3600);
		}
	}

	public function create(array $url_params): string
	{
		$sefstring2 = $sefstring3 = '';

		foreach ($url_params as $key => $value) {
			if ($value == '') {
				$sefstring3 .= $key . './';
			} else {
				if ($key === 'sa') {
					$this->type = $value;
					$sefstring2 .= $value . '/';
				}

				if ($key === 'id') {
					if ($this->type === 'tags')
						$sefstring2 .= $this->tags[$value] . '/';

					if ($this->type === 'categories')
						$sefstring2 .= $this->categories[$value] . '/';
				}

				if ($key === 'sort')
					$sefstring2 .= 'sort.' . $value . '/';

				if ($key === 'start')
					$sefstring2 .= 'start.' . $value . '/';
			}
		}

		$sefstring = $sefstring2;
		$sefstring .= $sefstring3;

		return $sefstring;
	}

	public function route(array $url_params): array
	{
		global $smcFunc;

		$querystring = [];

		if (isset($url_params[1])) {
			if ($url_params[0] === 'tags')
				$item = array_search(urlencode($smcFunc['strtolower']($url_params[1])), $this->tags);

			if ($url_params[0] === 'categories')
				$item = array_search(urlencode($smcFunc['strtolower']($url_params[1])), $this->categories);

			if (isset($item)) {
				$temp = [];
				$part = 'sa=' . $url_params[0] . '&id=' . $item;

				if (isset($url_params[2])) {
					$start = explode('.', $url_params[2]);
					$part .= '&' . $start[0] . '=' . $start[1];
				}
				
				parse_str($part, $temp);
				$querystring += $temp;

				return $querystring;
			}
		}

		foreach ($url_params as $part) {
			$temp = [];

			if (str_contains($part, '.'))
				$part = substr_replace($part, '=', strpos($part, '.'), 1);

			if ($url_params[0] === 'tags')
				$part = 'sa=tags';

			if ($url_params[0] === 'categories')
				$part = 'sa=categories';

			parse_str($part, $temp);
			$querystring += $temp;
		}

		return $querystring;
	}
}

```

Now your tags and categories URLs will be like this: `/portal/tags/tag_name/` and `/portal/categories/cat_name/`