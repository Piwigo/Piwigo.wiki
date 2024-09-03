## Avoid search engines to follow search links

Piwigo 14 introduced the "search in set" button/icon. Unfortunately it is followed by search engine robots and then indexed. In commit https://github.com/Piwigo/Piwigo/commit/b6789d4de9f701f4de01ae2ede439f413a4044a5 we ask robots to avoid indexing the search pages, but it would also be good to ask them to not follow links. If your theme has an `index.tpl` template, add ` rel="nofollow"` on icon link and button link.

## How to integrate a browsers built-in PDF reader to a theme

This is for themes that don't inherit picture.tpl or picture_content.tpl from default. 

A new configuration setting is added : `$['pdf_viewer_filesize_threshold']` this value is set in MB (megabytes). This corresponds to the treshold where we no longer display the web browsers PDF viewer.

In order to implement the PDF reader, please include in your themes the following :


### picture.tpl
In picture.tpl or where the picture infos are found this is what allows the number of pages for the PDF to be displayed. the HTML is to be adapted to the themes template.

```
{if isset($PDF_NB_PAGES) and $current.path_ext=="pdf" }
  <div id="Pages" class="imageInfo">
    <dt>{'Pages'|@translate}</dt>
      <dd>{$PDF_NB_PAGES}</dd>
    </div>
{/if}
```

### picture_content.tpl
In the picture_content or where the img tag is for displaying the picture we need to test if the file is a PDF. if this is true then we use an embed tag instead. We also check if the PDF file is bigger than PDF_VIEWER_FILESIZE_THRESHOLD

```
{if isset($current.path_ext) and $current.path_ext == 'pdf' and $current.filesize < $PDF_VIEWER_FILESIZE_THRESHOLD}
  <div>
    <embed src="{$ROOT_URL}{$current.path}" type="application/pdf"/>
  </div>
{else}
  <img class="file-ext-{if isset($current.file_ext)}{$current.file_ext}{/if} path-ext-{if isset($current.path_ext)}{$current.path_ext}{/if}" {if (isset($current.path_ext) and $current.path_ext == 'svg')} src="{$current.path}" {elseif $current.selected_derivative->is_cached()}src="{$current.selected_derivative->get_url()}"{$current.selected_derivative->get_size_htm()}{else}src="{$ROOT_URL}{$themeconf.img_dir}/ajax_loader.gif" data-src="{$current.selected_derivative->get_url()}"{/if} alt="{$ALT_IMG}" id="theMainImage" usemap="#map{$current.selected_derivative->get_type()}" title="{if isset($COMMENT_IMG)}{$COMMENT_IMG|@strip_tags:false|@replace:'"':' '}{else}{$current.TITLE_ESC} - {$ALT_IMG}{/if}">
	
  {if isset($current.path_ext) and $current.path_ext == 'pdf' and $current.filesize > $PDF_VIEWER_FILESIZE_THRESHOLD}
  <div class="pdf-too-heavy">
    {'The PDF you requested is too large to display on this page.'|translate}</br>
    <a href="{$ROOT_URL}{$current.path}" target="_blank">{'Click here to display it'|translate}</a>
  </div>
  {/if}
{/if}
```
