## Body classes and data

Classes and dataset have been added to the body tag of the gallery HTML. 
These classes and data allow specific pages to be selected when customising with CSS and Javascript. It will not appear in themes that have their own _header.tpl_ unless `class="{foreach from=$BODY_CLASSES item=class}{$class} {/foreach}" data-infos={$BODY_DATA}` is added to the body tag.

It should look something like this:
`<body id="{$BODY_ID}" class="{foreach from=$BODY_CLASSES item=class}{$class} {/foreach}"  data-infos="{$BODY_DATA}">`

The classes are specific to the page displayed and look like this: `class="section-categories category-39 image-143 "`

The data-infos uses the same information but as JSON with key/value for selecting: `data-infos="{"section":"categories","category_id":"39","image_id":"143"}"`

Using the plugin statistics here is an example of what can be seleted using javascript: 
```
<script>
window.onload = function(e){ 
  var body = document.getElementsByTagName('Body');
  var json = JSON.parse(body[0].dataset.infos);

  var section = json.section;
  console.log(section);

  var category_id = json.category_id;
  console.log("category_id = " + category_id);

  var image_id= json.image_id;
  console.log("image_id = " +image_id);

  if(json.section == 'tags'){
    var tag_id= json.tag_ids[0];
    console.log("tag_id = " + tag_id);
  }
}
</script>
```




