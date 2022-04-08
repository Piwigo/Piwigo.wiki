## Body classes and data

Classes and dataset have been added to the body tag of the gallery HTML. 
These classes and data allow specific pages to be selected when customising with CSS and Javascript. It will not appear in themes that have their own _header.tpl_ unless `class="{foreach from=$BODY_CLASSES item=class}{$class} {/foreach}" data-infos={$BODY_DATA}` is added to the body tag.

It should look something like this:
`<body id="{$BODY_ID}" class="{foreach from=$BODY_CLASSES item=class}{$class} {/foreach}"  data-infos={$BODY_DATA}>`

The classes are specific to the page displayed and look like this: `class="section-categories category-39 image-143 "`

The data-infos uses the same information but as JSON with key/value for selecting: `data-infos="{"section":"categories","category_id":"39","image_id":"143"}"`

To select page with javascript something like this can be done (on the right is the console output):

![image](https://user-images.githubusercontent.com/54360213/162386965-6b1982a4-0da9-45fd-8c86-16388870efd1.png)
![image](https://user-images.githubusercontent.com/54360213/162386597-2ca7faca-9bb2-4722-b0bf-a77f99e0847d.png)



