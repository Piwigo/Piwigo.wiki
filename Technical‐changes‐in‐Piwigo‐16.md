## Piwigo standard pages
The standard pages theme was created to be able to have common templates for certain pages no matter the theme set for each user (currently: login, register and forgotten password). To implement these pages in a theme, you need to add ```'use_standard_pages' => true``` to the ```$themeconf``` array that should be in themeconf.inc.php. This forces the use of these templates even if the webmaster hasn't checked the configuration via the adminstration. The advantage to using these templates means you don't have to reimplement them in your theme.

For example
```
$themeconf = array(
  'name' => 'default',
  'icon_dir' => 'themes/default/icon',
  'img_dir' => 'themes/default/images',
  'mime_icon_dir' => 'themes/default/icon/mimetypes/',
  'local_head' => 'local_head.tpl',
  'use_standard_pages' => true
);
```