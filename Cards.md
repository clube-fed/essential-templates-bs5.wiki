## Overview:
Cards, aka Callouts, are leveraging bootstrap's card model.

**Reference links:** [Bootstrap 5.3 Cards](https://getbootstrap.com/docs/5.2/components/card/)

**Jump to:** 
|[Cards 1](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-1)|[Cards 1 B](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-1-b)|[Cards 1 C](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-1-c)|
| ------------- | ------------- | ------------- |
|[![Cards 1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards1.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-1)|[![Cards 1 B](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards1b.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-1-b)|[![Cards 1 C](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards1c.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-1-c)|

|[Cards 2](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-2)|[Cards 3](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-3)|
| ------------- | ------------- |
|[![Cards 2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards2.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-2)|[![Cards 3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards3.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Cards#cards-3)|
***


### Linked Captions (All Cards)
```html
<a href="#">Callout Title Here</a>
```

### Cards 1:
![Cards v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards1.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt1">
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
</div>
<!-- end card-deck -->
```
*Version-specific JS:*
```javascript
$j( '.card-deck.opt1 .card' ).each( function(){    
    if (!$j.trim($j('.card-img-overlay .mpContent a',this).html()).length){ 
	   $j(this).addClass('card-no-link');
    };
    var callout_href = $j('.card-img-overlay .mpContent a',this).attr("href");
    var callout_target = $j('.card-img-overlay .mpContent a',this).attr("target");
    var outerCalloutAnchor = $j( "<a class='card-link-wrap'></a>" ).attr( "href", callout_href).attr( "target", callout_target);
    $j(this).wrapInner( outerCalloutAnchor );
    $j(this).append("<div class='card-admin'><div class='card-cte-img'></div><div class='card-cte-txt'></div></div>");    
    $j(this).find('.card-bg-img').css('background-image', "url("+ $j(this).find('.card-bg-img .mpContent img').attr("src") +")");    
    var calloutTitle = $j.trim($j('.card-img-overlay .mpContent',this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-bg-img .mpContent img',this).attr('alt');
    if (typeof altAttr !== typeof undefined && altAttr !== false) {
      // Element has alt attribute
    }else {
        $j('.card-bg-img .mpContent img',this).attr('alt',ImageAltText);
    }
    if(!$j.trim($j('.card-bg-img .mpContent',this).html()).length) { 
	$j(this).addClass('emptyCard');
    };
    var imgCte = $j('.card-bg-img', this).children('.clickToEditDiv').detach();
    var txtCte = $j('.card-img-overlay', this).children('.clickToEditDiv').detach();
    $j(this).find('.card-admin .card-cte-img').append(imgCte);
    $j(this).find('.card-admin .card-cte-txt').append(txtCte);
    $j(this).find('.figure-bg-img .mpContent').contents().unwrap();
    $j(this).find('.card-img-overlay .mpContent a').contents().unwrap();
});
```
[Example](#)
***
### Cards 1 B:
![Cards v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards1b.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt1 opt-b">
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
</div>
<!-- end card-deck -->
```
***
### Cards 1 C:
![Cards v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards1c.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt1 opt-c">
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
</div>
<!-- end card-deck -->
```
***
### Cards 2:
![Cards v2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards2.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt2">
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
<div class="card">
<div class="card-bg-img">MINIPAGEPLUGINHERE</div>
<div class="card-img-overlay">MINIPAGEPLUGINHERE</div>
</div>
</div>
<!-- end card-deck -->
```
*Version-specific JS:*
```javascript
$j('.card-group.opt2 .card').each(function () {
    if (!$j.trim($j('.card-text .mpContent a', this).html()).length) {
        $j(this).addClass('card-no-link');
    };
    var callout_href = $j('.card-text .mpContent a', this).attr("href");
    var callout_target = $j('.card-text .mpContent a', this).attr("target");
    var outerCalloutAnchor = $j("<a class='card-link-wrap'></a>").attr("href", callout_href).attr("target", callout_target);
    $j(this).wrapInner(outerCalloutAnchor);
    $j(this).append("<div class='card-admin'><div class='card-cte-img'></div><div class='card-cte-txt'></div></div>");
    $j(this).find('.card-bg-img').css('background-image', "url(" + $j(this).find('.card-bg-img .mpContent img').attr("src") + ")");
    var calloutTitle = $j.trim($j('.card-text .mpContent', this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-img .mpContent img', this).attr('alt');
    if (altAttr) {
        // Element has alt attribute
    } else {
        $j('.card-img .mpContent img', this).attr('alt', ImageAltText);
    }
    var imgCte = $j('.card-img', this).children('.clickToEditDiv').detach();
    var txtCte = $j('.card-text', this).children('.clickToEditDiv').detach();
    $j(this).find('.card-admin .card-cte-img').append(imgCte);
    $j(this).find('.card-admin .card-cte-txt').append(txtCte);
    $j(this).find('.card-text .mpContent a').contents().unwrap();
});
```
[Example](https://summitparkclub.com/)
***
### Cards 3:
![Cards v3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cards3.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt3">
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
<!-- end card-deck -->
```
*Version-specific JS:*
```javascript
$j('.card-panels.opt3 .card').each(function () {
    $j('.card-text .mpContent > a:not([class*="abut"])', this).append("<span class='nc-icon-outline arrows-1_circle-right-37'></span>");
    // Add alt text to images based on callout title
    var calloutTitle = $j.trim($j('.card-text .mpContent > *:first-child', this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-img .mpContent img', this).attr('alt');
    if (altAttr) {
        // Element has alt attribute
    } else {
        $j('.card-img .mpContent img', this).attr('alt', ImageAltText);
    }
});
```
[Example](https://summitparkclub.com/)
***