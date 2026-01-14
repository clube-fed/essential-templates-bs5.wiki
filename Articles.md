## Overview:
For the "view all" link, go to the site nav structure in Sitebuilder, then go to Admin > Main Tools > right-click on Articles > View Module. Copy the URL that opens and paste it as your "view all" URL in whichever of the below layouts you use. Then you can add `&tview=2` to the URL if you want it to land on the Archive tab instead of Current Articles.

**Jump to:** 
|[Articles 1](https://github.com/clube-fed/essential-templates-bs5/wiki/Articles#articles-1)|
| ------------- |
|[![Articles v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/articles1.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Articles#articles-1)|
   
Archived: [Bootstrap 4 Articles](https://github.com/clube-fed/essential-templates-2020/wiki/Articles)
***

### Articles 1:
![Articles v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/articles1.jpg)

*Version-specific HTML:*
```html
<div class="bg-gray">
<div class="container">
<div class="row justify-content-center">
<div class="col">
<div class="articles opt1">
<div class="priv-hm-title">Latest News &amp; Announcements</div>
<a class="view-all-link" href="https://www.summitparkclub.com/default.aspx?p=v35ArticleList&amp;ssid=">View News Articles</a>
ARTICLESPLUGINHERE
</div>
<!-- end articles -->
</div>
</div>
</div>
</div>
```
*Articles - **Item HTML**:*
```html
<a class="article-wrap" href="##ARTICLELINK##">
<div class="article-info">
<!--<div class="article-postdate">Posted ##POSTDATE##</div>-->
<div class="article-subject">##SUBJECT##</div>
<div class="article-cta"><span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
[Example](https://www.summitparkclub.com/)
***