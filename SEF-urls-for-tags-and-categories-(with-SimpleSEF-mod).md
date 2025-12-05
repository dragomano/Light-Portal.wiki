* Install [SimpleSEF](https://github.com/dragomano/SimpleSEF)
* Create /Sources/SimpleSEF-Ext/portal/ssef_portal.php:
```php
<?php declare(strict_types=1);

/**
 * Class to handle urls like
 * ?action=portal;sa=tags;id={tag_id} and
 * ?action=portal;sa=categories;id={category_id}
 * ?action=portal;sa=promote;t={topic_id}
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
		global $smcFunc, $language;

		if (($this->categories = cache_get_data('lp_sef_categories', 3600)) === null) {
			$result = $smcFunc['db_query']('', /** @lang text */ '
				SELECT c.category_id, c.slug, t.title
				FROM {db_prefix}lp_categories AS c
					LEFT JOIN {db_prefix}lp_translations AS t ON (
						c.category_id = t.item_id AND t.type = {literal:category} AND t.lang = {string:lang}
					)
				ORDER BY c.category_id',
				[
					'lang' => $language,
				]
			);

			$this->categories[0] = urlencode('no-category');
			while ($row = $smcFunc['db_fetch_assoc']($result)) {
				$this->categories[$row['category_id']] = $row['slug'] ?: urlencode($smcFunc['strtolower']($row['title']));
			}

			$smcFunc['db_free_result']($result);

			cache_put_data('lp_sef_categories', $this->categories, 3600);
		}

		if (($this->tags = cache_get_data('lp_sef_tags', 3600)) === null) {
			$result = $smcFunc['db_query']('', /** @lang text */ '
				SELECT tag.tag_id, tag.slug, t.title
				FROM {db_prefix}lp_tags AS tag
					LEFT JOIN {db_prefix}lp_translations AS t ON (
						tag.tag_id = t.item_id AND t.type = {literal:tag} AND t.lang = {string:lang}
					)
				ORDER BY tag.tag_id',
				[
					'lang' => $language,
				]
			);

			while ($row = $smcFunc['db_fetch_assoc']($result)) {
				$this->tags[$row['tag_id']] = $row['slug'] ?: urlencode($smcFunc['strtolower']($row['title']));
			}

			$smcFunc['db_free_result']($result);

			cache_put_data('lp_sef_tags', $this->tags, 3600);
		}
	}

	public function create(array $url_params): string
	{
		$sefstring2 = $sefstring3 = '';

		foreach ($url_params as $key => $value) {
			if ($value === '') {
				$sefstring3 .= $key . './';
			} else {
				if ($key === 'sa') {
					$this->type = $value;
					$sefstring2 .= $value . '/';
				}

				if ($key === 'id') {
					if ($this->type === 'categories') {
						$sefstring2 .= $this->categories[$value] . '/';
					}

					if ($this->type === 'tags') {
						$sefstring2 .= $this->tags[$value] . '/';
					}
				}

				if ($key === 't') {
					if ($this->type === 'promote') {
						$sefstring2 .= $value . '/';
					}
				}

				if ($key === 'sort') {
					$sefstring2 .= 'sort.' . $value . '/';
				}

				if ($key === 'start') {
					$sefstring2 .= 'start.' . $value . '/';
				}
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

		$item = false;

		if (isset($url_params[1])) {
			if ($url_params[0] === 'categories') {
				$item = array_search(urlencode($smcFunc['strtolower']($url_params[1])), $this->categories);
			}

			if ($url_params[0] === 'tags') {
				$item = array_search(urlencode($smcFunc['strtolower']($url_params[1])), $this->tags);
			}

			$part = 'sa=' . $url_params[0];

			if ($item !== false) {
				$part .= '&id=' . $item;
			}

			if ($url_params[0] === 'promote') {
				$part .= '&t=' . $url_params[1];
			}

			$temp = [];

			if (isset($url_params[2])) {
				$start = explode('.', $url_params[2]);
				$part .= '&' . $start[0] . '=' . $start[1];
			}

			parse_str($part, $temp);
			$querystring += $temp;

			return $querystring;
		}

		foreach ($url_params as $part) {
			$temp = [];

			if (str_contains($part, '.')) {
				$part = substr_replace($part, '=', strpos($part, '.'), 1);
			}

			if ($url_params[0] === 'categories') {
				$part = 'sa=categories';
			}

			if ($url_params[0] === 'tags') {
				$part = 'sa=tags';
			}

			if ($url_params[0] === 'promote') {
				$part = 'sa=promote';
			}

			parse_str($part, $temp);
			$querystring += $temp;
		}

		return $querystring;
	}
}
```

Now your tags and categories URLs will be like this: `/portal/tags/tag_name/` and `/portal/categories/cat_name/`