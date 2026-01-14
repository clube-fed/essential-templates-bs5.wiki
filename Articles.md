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
<div class="articles opt1">
<div class="priv-hm-title">Latest News</div>
[ARTICLES PLUGIN HERE]
<a class="view-all-link" href="default.aspx?p=v35ArticleList&ssid=">Archived News</a>
</div>
[MINIPAGE PLUGIN HERE]
```
*Articles - **Item HTML**:*
```html
<a href="##ARTICLELINK##" class="article-title">##SUBJECT##</a>
<div class="article-date">Posted ##POSTDATE##</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=21&ssid=100064&vnf=1)

*Two Column HTML*
```html
<div class="container-fluid two-column">
<div class="row">
<div class="col-lg-9">Calendar</div>
<div class="col-lg-3">Articles</div>
</div>
</div>
```
***