## People

Piwigo 17 adds people management ([#2560](https://github.com/Piwigo/Piwigo/issues/2560)): a person can be associated to a photo, with an optional face box.

### How to display people in a theme

This is for themes that don't inherit `picture.tpl` from default.

`picture.php` assigns `$related_people` only if the current user is allowed to see people and if People is enabled in the Photo Properties. Add this where the picture infos are, the HTML is to be adapted to the theme's template:

```smarty
{if isset($related_people)}
{combine_css path="themes/default/css/people.css"}
{combine_script id='picture_people' load='footer' require='jquery' path='themes/default/js/picture_people.js'}
<div id="People" class="imageInfo">
  <dt>{'People'|@translate}</dt>
  <dd><div class="people-avatars">
  {foreach from=$related_people item=person}
    <div class="people-person"{if isset($person.face)} data-name="{$person.name|escape:html}" data-box="{$person.box_x1},{$person.box_y1},{$person.box_x2},{$person.box_y2}" data-width="{$person.image_width}"{/if}>
      {if isset($person.face)}
      <a class="people-avatar" href="{$person.URL}" style="background-size:{$person.face.size}% auto;background-position:{$person.face.x}% {$person.face.y}%;"></a>
      {else}
      <a class="people-avatar people-avatar-empty" href="{$person.URL}">{$person.initial|escape:html}</a>
      {/if}
      <div class="people-tooltip">
        <b>{$person.name|escape:html}</b>
        {if isset($person.face)}<i>{'Click to highlight on the photo'|@translate}</i>{/if}
        <a href="{$person.URL}">{'See all the photos'|@translate}</a>
      </div>
    </div>
  {/foreach}
  </div></dd>
</div>
{/if}
```

The face and the highlight frame use the image `#theMainImage`, keep this id on the main photo.

## Requirements

Piwigo 17 requires **PHP 8.2** or later ([#2627](https://github.com/Piwigo/Piwigo/issues/2627)), and **MySQL 5.7.7** or **MariaDB 10.2.2** at least (see InnoDB and utf8mb4 below). Extensions for Piwigo 17 can use PHP 8.2 syntax and functions.

## InnoDB and utf8mb4

Piwigo tables now use the InnoDB storage engine and the utf8mb4 character set ([#539](https://github.com/Piwigo/Piwigo/issues/539)): emojis can be stored in any text column. utf8mb4 + InnoDB needs large index prefixes (3072 bytes), enabled by default since MySQL 5.7.7 and MariaDB 10.2.2: below that, an indexed `VARCHAR(255)` in utf8mb4 (1020 bytes) would fail.

The collation is `utf8mb4_unicode_520_ci` when available, otherwise `utf8mb4_unicode_ci`. Avoid `utf8mb4_general_ci`: it gives the same weight to every emoji ('😤' = '😀'). Case and accent sensitive columns (`users.username`, `categories.permalink`, `tags.url_name`...) use `utf8mb4_bin`.

### Upgrade from Piwigo 16

The upgrade converts the existing tables (migration 184). It is idempotent: if it stops (timeout on a big history table), running it again resumes where it stopped.

* With a table prefix, all the tables starting with the prefix are converted: core tables and plugin tables.
* Without a table prefix, Piwigo cannot tell its plugin tables from the tables of another application sharing the same database: only core tables are converted, unless `$conf['db_dedicated_to_piwigo'] = true;` is set in your local configuration. The upgrade lists the tables not converted, with the query to convert each of them.

### Creating tables in a plugin

`pwg_query()` now rewrites `CREATE TABLE` and `ALTER TABLE` queries, so that existing plugins create InnoDB/utf8mb4 tables without any change:

* `ENGINE=MyISAM` (or the old `TYPE=MyISAM`) becomes `ENGINE=InnoDB`, except for temporary tables
* `utf8` and `utf8mb3` charsets become `utf8mb4`, `utf8_bin` becomes `utf8mb4_bin`, other utf8 collations become the collation of the core tables
* a new table without charset gets `DEFAULT CHARSET=utf8mb4` and the collation of the core tables
* a table explicitly created in another charset (latin1...) keeps it

Use the same collation as the core tables: a join on text columns with different collations fails with "Illegal mix of collations". New functions in `include/dblayer/functions_mysqli.inc.php` help with that:

* `pwg_db_get_charset()`: charset for the connection and new tables (a `DB_CHARSET` set to `utf8` in an old `local/config/database.inc.php` is read as `utf8mb4`)
* `pwg_db_get_collation()`: collation of the core tables (or `DB_COLLATE` if set)
* `pwg_db_get_best_collation()`: best utf8mb4 collation available on the server

`create_table_add_character_set()` uses them too.

## API

### Parameter `display` for images ([#2626](https://github.com/Piwigo/Piwigo/issues/2626), [#2638](https://github.com/Piwigo/Piwigo/issues/2638))

`pwg.images.search`, `pwg.categories.getImages` and the new `pwg.images.getList` accept a `display` parameter, like `pwg.users.getList`: a comma separated list of the fields to return for each image.

* `basics` (default) is the historical response: without the parameter, responses are unchanged (JSON and XML)
* `all` returns every field
* `id` is always returned, unknown values are ignored

New fields, only returned when requested:

* `tags`: all the tags of each image, same format as `pwg.images.getInfo`
* `derivatives.<type>`: a single size, for example `derivatives.medium` (each size costs a `filemtime()`, ask only for the ones you need). `available_sizes` in `pwg.session.getStatus` lists the sizes enabled on the gallery, a disabled size falls back to the closest enabled one
* `author`, `filesize`, `rating_score`, `date_metadata_update`, `latitude`, `longitude`, `lastmodified`, `nb_comments`
* `added_by`, `level`, `md5sum`, `rotation`, `coi`, `representative_ext` (`added_by`, `level` and `rotation` as integers)
* `categories` (already in the basics of `pwg.categories.getImages`)

Albums, tags and number of comments are fetched with one query for the whole list, not image by image. Example:

```
ws.php?format=json&method=pwg.categories.getImages&cat_id=12&display=name,tags,derivatives.medium
```

`pwg.tags.getImages` is unchanged.

### New method `pwg.images.getList` ([#981](https://github.com/Piwigo/Piwigo/issues/981))

Returns the images of a list of `image_id` (at most `$conf['ws_max_images_per_page']`, 500 by default), in the same order, with the same `display` parameter. Duplicate ids are returned once. Images that don't exist or that the user can't see are left out, without error. `pwg.images.getInfo` is unchanged.

```
ws.php?format=json&method=pwg.images.getList&image_id=45,12,78&display=name,derivatives.thumb
```

### `pwg.images.setInfo` accepts several `image_id` ([#2628](https://github.com/Piwigo/Piwigo/issues/2628))

`image_id` can now be a list: the same values are applied to all images, as the global mode of the batch manager.

* `single_value_mode` and `multiple_value_mode` are evaluated image by image: `fill_if_empty` only fills the images where the field is empty
* `file` is not allowed with several images
* all or nothing: every image must exist and every parameter must be valid before anything is changed

With a single `image_id`, responses and error messages are unchanged.

**Change of behaviour:** an unknown album in `categories` used to be silently ignored, with an "ok" answer. It now returns a 404 error listing the unknown albums, before anything is changed (for a single image too).

### Lists of integers as a comma separated string ([#2629](https://github.com/Piwigo/Piwigo/issues/2629))

PHP counts each element of a list (`image_id[]=1&image_id[]=2...`) as an input variable, and silently drops the variables beyond `max_input_vars` (1000 by default): long lists were truncated, along with the parameters sent after them, and the API still answered "ok".

Parameters declared with `WS_PARAM_FORCE_ARRAY` and an integer type (`image_id`, `tag_id`...) now also accept a comma separated string, `image_id=1,2,3`: a single input variable, whatever the number of ids. The array syntax works as before.

`reflection.getMethodDetails` now tells if a parameter has `WS_PARAM_FORCE_ARRAY` (`forceArray`), and the API explorer (`tools/ws.htm`) explains the two separators: a pipe sends one variable per value, a comma (integer lists only) sends a single variable.

## Upload: MIME type check ([#2550](https://github.com/Piwigo/Piwigo/issues/2550), [#2625](https://github.com/Piwigo/Piwigo/issues/2625))

Until Piwigo 16, only images were checked on their content (with `getimagesize()`), other files were accepted on their extension alone. Each uploaded file, from the upload form or from the API, is now checked with PHP `finfo`: its MIME type must be one of the types expected for its extension, listed in `$conf['mime_types_for_ext']`. Otherwise the file is deleted and the upload fails (HTTP 415 in the API).

If your plugin authorizes a new extension for upload (by adding it to `$conf['file_ext']` or `$conf['picture_ext']`), also declare its MIME types, otherwise the webmaster gets a warning in the administration:

```php
$conf['mime_types_for_ext']['xyz'] = array('application/x-xyz');
```

The extension is lowercased before the check: an uppercase extension added by a plugin is covered by its lowercase equivalent.