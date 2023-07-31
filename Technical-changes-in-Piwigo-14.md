## New search

* `search_rules.tpl` was removed
* In template `index.tpl`, variable `$U_SEARCH_RULES` is no longer provided.

In order to implement the new search, please include in your themes the following :
```
{if !empty($SEARCH_ID)}
  {include file='themes/default/template/include/search_filters.inc.tpl'}
{/if}
```
It will add all the filters available on the search so you can use them.

Also add the elseif condition after thumbnails section : 
```
{if !empty($THUMBNAILS)}
<div class="loader"><img src="{$ROOT_URL}{$themeconf.img_dir}/ajax_loader.gif"></div>

<ul class="thumbnails" id="thumbnails">
  {$THUMBNAILS}
</ul>

{else if !empty($SEARCH_ID)}
<div class="mcs-no-result">
  <div class="text">
    <span class="top">{'No results are available.'|@translate}</span>
    <span class="bot">{'You can try to edit your filters and perform a new search.'|translate}</span>
  </div>
</div>
{/if}
```

For the CSS, keep in mind that you can overload it so it fits you theme's style. Currently the search's CSS is done only for modus, for other themes, you'll need to overload it.