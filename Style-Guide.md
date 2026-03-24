## Overview:
Roger has graciously put together a Style Guide generator for the team. If you'd like to use that, it is located [here](https://clubessential.s3.us-east-1.amazonaws.com/sites/A_Master/library/css/rhClub_css/OneStop/index.html#oneGuide). Roger's description of the generator as of 12/5/22: "_Simple Settings at the top will let you add or remove secondary buttons, the icons list and the prerendered accordion/tabstrip. Choosing yes for the accords will swap those parts out with a PluginHere text you can double click and insert template on (Also removes the extra styles needed for the prerendered since if you're adding in the plugin they will just make the page more cluttered). Added in Albums section. Changed images back to the Square Default while adding in 5 preset items by default that appear on almost all builds (Pub Banner, Banner, Quicklinks, Login, and Events) with generic sizes. Cleaned up the JS some to work better with the essential templates as well._"

If not using the generated style guide described above, please proceed below.
***

Copy the below html and paste it into the page html of your Style Guide page. Then add the four plugins at the bottom (two photo albums, accordion, and tabstrip) and customize all of the placeholders with your site specific style attributes.

*Note: The globalScripts.js now includes script that automatically fills in the heading property values.

For the two photo album demos, see [Basic Scroll Album](https://github.com/clube-fed/essential-templates-bs5/wiki/Albums#basic-scrolling-album) and [Basic Thumbnails Gallery](https://github.com/clube-fed/essential-templates-bs5/wiki/Albums#basic-thumbnails-gallery) for the code within the plugins.

For the icons section, assuming they are Nucleo icons, the classes for them can be found here: [Nucleo Outline](https://clubessential.s3.amazonaws.com/fonts/outline/demo.html), [Nucleo Glyph](https://clubessential.s3.amazonaws.com/fonts/glyph/demo.html), [Nucleo Mini](https://clubessential.s3.amazonaws.com/fonts/mini/demo.html).



***

### Style Guide:

*HTML:*
```
<section class="style-guide">
<!-- Begin CSS Block -->
<style>
    .style-guide{ width: 100%; padding: 20px 0; margin: 0 auto; }
    .guide-section{ margin: 0 0 30px; }
    .guide-title{
    padding: 0 20px 20px; margin: 0 0 20px; border-bottom: 1px solid; clear: both;
    font-size: 3rem; line-height: 1; text-align: center;
    }
    .guide-extra-styles{ text-align: center; }
    .guide-extra-styles > div{ margin: 20px 0; }
    .guide-extra-styles > div ul, .guide-extra-styles > div ol{ text-align: left; }
    .single-style{ margin: 20px 0; }
    .single-style h1, .single-style h2, .single-style h3, .single-style h4, .single-style h5, .single-style h6, .single-style p{ margin: 0 !important; }
    .single-style > div{ display: inline-block; vertical-align: top; }
    .single-style > div:first-child{ width: 60%; padding-right: 30px;  }
    .single-style > div:last-child{ width: 35%; padding-left: 30px; border-left: 1px solid #DDD; }
    .guide-colors{ text-align: center; font-size: 0; }
    .guide-color{ display: inline-block; vertical-align: top; margin: 15px 5px; font-size: 16px; text-align: center;text-transform: uppercase;font-weight: 600;letter-spacing: 1px;}
    .guide-color > div:first-child{ min-width: 115px; height: 90px; border: 2px solid #DDD; border-bottom: 0; }
    .guide-color > div:last-child{ padding: 15px; border: 2px solid #DDD; border-top: 0; }
    .example_image{margin:0 auto;position:relative;background:rgba(0,0,0,0.5);border:5px solid #F0F0F0;}
    .example_image > a{display:block;z-index:97;border:none!important;height:100%;}
    .sitewrap .example_image > a {aspect-ratio:16/9;}
    .example_image > a:hover .img{-ms-filter:progid:DXImageTransform.Microsoft.Alpha(Opacity=100);filter:alpha(opacity=100);-moz-opacity:1;-khtml-opacity:1;opacity:1}
    .example_image > a:hover .example_link span{display:none}
    .example_image .img{width:100%;height:100%;position:absolute;top:0;left:0;-ms-filter:progid:DXImageTransform.Microsoft.Alpha(Opacity=10);filter:alpha(opacity=10);-moz-opacity:.1;-khtml-opacity:.1;opacity:.1;background-repeat:no-repeat;background-size:cover;background-position:center center}
    .example_image .example_link{display:flex;flex-direction:column;justify-content:center;align-items:center;vertical-align:middle;text-align:center;height:100%;}
    .example_image .example_link .example_size{font-size:30px;line-height:40px;letter-spacing:0}
    .example_image .example_link span{display:block;margin:0 auto;padding:5px 20px;font-size:20px;line-height:20px;font-weight:400;letter-spacing:1px;color:#FFF;text-align:center;text-transform:uppercase}
    @media(max-width: 991px){
    .single-style > div:first-child{ width: 100%; border: none; }
    .single-style > div:last-child{ width: 100%; }
    }
    .guide-icons > div {display:flex;align-items:center;margin:0 auto;max-width:640px;padding:15px;border-bottom: 1px solid #DDD;}
    .guide-icons > div code {margin-left:3rem;}
    @media (min-width:1200px) {
    .guide-section.guide-icons {display: flex;flex-wrap: wrap;justify-content: space-between;column-gap: 3rem;}
    .guide-section.guide-icons>div {
    flex: 0 0 48%;margin:0;
    }
    }
</style>
<!-- End CSS Block -->
<!-- Image Block -->
<div class="container">
<div class="row justify-content-center">
<div class="col-12">
<section class="guide-title"><span>Image Sizes</span></section>
<section class="guide-section guide-images">
<div class="images">
<div class="row justify-content-center row-cols-1 row-cols-md-2">
<div class="col mb-2h example">
<div class="example_image">
<a href="#" target="_blank">
<div class="example_link">
<span class="example_size fs-3">DIMENSIONSHERE</span><span class="fs-2">DESCRIPTIONHERE</span>
<div class="img img-fluid" style="background-image: url('https://www.ceclients.com/sites/SITEDIRECTORYHERE/images/dynamic/getImage.gif?ID=999999')"></div>
</div>
</a>
</div>
</div>
<!-- end guide image -->
<div class="col mb-2h example">
<div class="example_image">
<a href="#" target="_blank">
<div class="example_link">
<span class="example_size fs-3">DIMENSIONSHERE</span><span class="fs-2">DESCRIPTIONHERE</span>
<div class="img img-fluid" style="background-image: url('https://www.ceclients.com/sites/SITEDIRECTORYHERE/images/dynamic/getImage.gif?ID=999999')"></div>
</div>
</a>
</div>
</div>
<!-- end guide image -->
</div>
</div>
</section>
</div>
</div>
</div>
<!-- End Image Block -->
<!-- Begin Style Block -->
<div class="container">
<div class="row justify-content-center">
<div class="col-12">
<section class="guide-title"><span>Styles</span></section>
<section class="guide-section guide-styles">
<div class="single-style">
<div>
<h1>H1 Lorem Ipsum Dolor</h1>
</div>
<div>
<p>H1</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
<div class="single-style">
<div>
<h2>H2 Lorem Ipsum Dolor Sit Amet.</h2>
</div>
<div>
<p>H2</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
<div class="single-style">
<div>
<h3>H3 Lorem Ipsum Dolor Sit Amet.</h3>
</div>
<div>
<p>H3</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
<div class="single-style">
<div>
<h4>H4 Lorem Ipsum Dolor Sit</h4>
</div>
<div>
<p>H4</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
<div class="single-style">
<div>
<h5>H5 Lorem Ipsum Dolor Sit</h5>
</div>
<div>
<p>H5</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
<div class="single-style">
<div>
<h6>H6 Lorem Ipsum Dolor Sit Amet.</h6>
</div>
<div>
<p>H6</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
<div class="single-style">
<div>
<p>P Lorem Ipsum Dolor Sit Amet.</p>
</div>
<div>
<p>P</p>
<p class="sgp-ff">font-family: </p>
<p class="sgp-fs">font-size: </p>
<p class="sgp-fw">font-weight: </p>
<p class="sgp-c">color: </p>
</div>
</div>
</section>
<section class="guide-section guide-extra-styles">
<div>
<ol style="display:inline-block;">
    <li>Ordered List</li>
    <li>Lorem ipsum dolor sit amet.</li>
    <li>Duis sollicitudin fermentum metus.</li>
    <li>Aliquam posuere in risus ut egestas.</li>
</ol>
<ul style="display: inline-block;">
    <li>Unordered List</li>
    <li>Lorem ipsum dolor sit amet.</li>
    <li>Duis sollicitudin fermentum metus.</li>
    <li>Aliquam posuere in risus ut egestas.</li>
</ul>
</div>
<div>
<button class="abut" style="margin:0 15px;">Button (.abut)</button><button class="abut-secondary" style="margin:0 15px;">Secondary Button (.abut-secondary)</button><!--<button class="abut-tertiary" style="margin:0 15px;">Tertiary Button (.abut-tertiary)</button>-->
</div>
<div>
<section class="guide-title mt-3"><span>Button Group</span></section>
<p class="mb-0">Create a table, add <code>table-button</code> or <code>table-button-secondary</code> class to the table.<br>
Any link placed inside the table will be given the appropriate button style.</p>
<table cellpadding="0" cellspacing="0" border="0" class="table-button">
    <tbody>
        <tr>
            <td><a href="#">Button One</a></td>
            <td><a href="#">Button Two</a></td>
            <td><a href="#">Longer Titled Button Three</a></td>
        </tr>
    </tbody>
</table>
<div class="alert alert-secondary" role="alert">
<p class="d-inline-block mb-0">Add <code>aligned-left</code> or <code>aligned-right</code> class to the table to align buttons left or right.</p>
<p class="d-inline-block mb-0">Add <code>uniform-widths</code> class to the table to give buttons uniform widths.</p>
</div>
</div>
</section>
<!-- End Style Block -->
<!-- Color Block -->
<section class="guide-title"><span>Colors</span></section>
<section class="guide-section guide-colors">
<div class="guide-color">
<div style="background-color: #111111"></div>
<div>#111111</div>
</div>
<div class="guide-color">
<div style="background-color: #222222"></div>
<div>#222222</div>
</div>
<div class="guide-color">
<div style="background-color: #333333"></div>
<div>#333333</div>
</div>
<div class="guide-color">
<div style="background-color: #444444"></div>
<div>#444444</div>
</div>
<div class="guide-color">
<div style="background-color: #555555"></div>
<div>#555555</div>
</div>
<div class="guide-color">
<div style="background-color: #ffffff"></div>
<div>#ffffff</div>
</div>
</section>
<!-- End Color Block -->
<!-- Icons Block -->
<section class="guide-title"><span>Icons</span></section>
<section class="guide-section guide-icons">
<div><span class="nc-icon-outline users_circle-10"></span><code>&lt;span class="nc-icon-outline users_circle-10"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-outline users_badge-13"></span><code>&lt;span class="nc-icon-outline users_badge-13"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-outline food_cutlery-77"></span><code>&lt;span class="nc-icon-outline food_cutlery-77"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-outline sport_golf"></span><code>&lt;span class="nc-icon-outline sport_golf"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-outline shopping_receipt"></span><code>&lt;span class="nc-icon-outline shopping_receipt"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-outline ui-1_calendar-60"></span><code>&lt;span class="nc-icon-outline ui-1_calendar-60"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-outline ui-1_lock"></span><code>&lt;span class="nc-icon-outline ui-1_lock"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph location_pin"></span><code>&lt;span class="nc-icon-glyph location_pin"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph ui-3_phone"></span><code>&lt;span class="nc-icon-glyph ui-3_phone"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph ui-1_email-85"></span><code>&lt;span class="nc-icon-glyph ui-1_email-85"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph social-1_logo-facebook"></span><code>&lt;span class="nc-icon-glyph social-1_logo-facebook"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph social-1_logo-fb-simple"></span><code>&lt;span class="nc-icon-glyph social-1_logo-fb-simple"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph social-1_logo-instagram"></span><code>&lt;span class="nc-icon-glyph social-1_logo-instagram"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph social-1_logo-linkedin"></span><code>&lt;span class="nc-icon-glyph social-1_logo-linkedin"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph-x social-1_logo-x"></span><code>&lt;span class="nc-icon-glyph-x social-1_logo-x"&gt;&lt;/span&gt;</code></div>
<div><span class="nc-icon-glyph social-1_logo-youtube"></span><code>&lt;span class="nc-icon-glyph social-1_logo-youtube"&gt;&lt;/span&gt;</code></div>
</section></div>
</div>
</div>
<!-- End Icons Block -->
<!-- Accordion Block -->
<div class="container">
<div class="row justify-content-center">
<div class="col-12 col-lg-9">
<section class="guide-title"><span>Accordion Demo</span></section>
<section class="guide-section guide-accordion">ACCORDIONPLUGINHERE</section></div>
</div>
</div>
<!-- End Accordion Block -->
<!-- Tabstrip Block -->
<div class="container">
<div class="row justify-content-center">
<div class="col-12">
<section class="guide-title"><span>Tabstrip Demo</span></section>
<section class="guide-section guide-tabstrip">TABSTRIPPLUGINHERE</section>
</div>
</div>
</div>
<!-- End Tabstrip Block -->
<!-- Scrolling Album Block -->
<div class="container">
<div class="row justify-content-center">
<div class="col-12">
<section class="guide-title"><span>Scrolling Album Demo</span></section>
<section class="guide-section guide-scrollalbum">
<div class="scroll-album">PHOTOALBUMPLUGINHERE</div>
</section></div>
</div>
</div>
<!-- End Scrolling Album Block -->
<!-- Scrolling Thumbs Gallery Block -->
<div class="container">
<div class="row justify-content-center">
<div class="col-12">
<section class="guide-title"><span>Thumbnails Gallery Demo</span></section>
<section class="guide-section guide-thumbsalbum">
<div class="thumbs-album">PHOTOALBUMPLUGINHERE</div>
</section>
</div>
</div>
</div>
<!-- End Thumbs Gallery Block -->
<!-- End Guide -->
</section>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=260&ssid=100552&vnf=1)
***