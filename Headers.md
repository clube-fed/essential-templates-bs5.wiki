## Overview:
**Desktop Nav:** The desktop nav is triggered by the `navbar-expand-*` class in the `nav` element. For example, all version examples below use `navbar-expand-xl`, which shows the desktop nav menu at 1200px and up.

**Mobile:** The mobile header should always look the same, regardless of which desktop version they have chosen (per Design Team). For this reason, there is a dedicated `header-mobile.scss` file in the layout folder.

**Resource links:** [Bootstrap 5.3 Navbar](https://getbootstrap.com/docs/5.2/components/navbar/)

**Jump to:** 
|[Header 1](https://github.com/clube-fed/essential-templates-bs5/wiki/Headers#header-1)|[Header 2](https://github.com/clube-fed/essential-templates-bs5/wiki/Headers#header-2)|
| ------------- | ------------- |
|[![Header 1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header1.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Headers#header-1)|[![Header 2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header2.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-2)|

|[Header 3](https://github.com/clube-fed/essential-templates-bs5/wiki/Headers#header-3)|[Header 4](https://github.com/clube-fed/essential-templates-bs5/wiki/Headers#header-4)|
| ------------- | ------------- |
|[![Header 3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header3.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-3)|[![Header 4](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header4.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-4)|

Archived: [Bootstrap 4 Headers](https://github.com/clube-fed/essential-templates-2020/wiki/Headers)
***

### Header 1:
![Header v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header1.jpg)  
* Left-aligned logo
* Right-aligned navigation
* Login/Logout with icon OR button style. In the Login/Logout item's sitebuilder properties, place either  
`nc-icon-glyph ui-1_lock` or `abut` (with Wrap Title box checked) in the Page Title Class field. 

*Version-specific HTML:*
```html
<header class="opt1">
<nav class="navbar navbar-expand-xl hideNav">
<div class="container-fluid">
<a class="navbar-brand" href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderColor2x.png" alt="Club logo" width="216"></a>
<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">UNORDEREDLISTMENUPLUGINHERE</div>
<!-- end navbar-collapse -->
</div>
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
[Lock icon Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=265&ssid=100558&vnf=1)  
[Button style Example](https://summitparkclub.com/)
***
### Header 2:
![Header v2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header2.jpg)
* Left-aligned logo
* Right-aligned navigation
* Right-aligned login with icon
* Has semitransparent background
* Has dedicated white logo for desktop, since mobile will be dark logo on white background.

*Version-specific HTML:*
```html
<header class="opt2">
<nav class="navbar navbar-expand-xl hideNav">
<div class="container-fluid">
<a class="navbar-brand" href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderWhite2x.png" alt="Club logo" width="216"></a>
<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">UNORDEREDLISTMENUPLUGINHERE</div>
<!-- end navbar-collapse -->
</div>
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=266&ssid=100559&vnf=1)
***
### Header 3:
![Header v3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header3.jpg)
* 

*Version-specific HTML:*
```html
<header class="opt3">
<nav class="navbar navbar-expand-xl hideNav">
<div class="container-fluid">
<a class="navbar-brand" href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderWhite2x.png" alt="Club logo" width="216" class="d-none d-xl-block"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderColor2x.png" alt="Club logo" width="216" class="d-xl-none"></a>
<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">UNORDEREDLISTMENUPLUGINHERE</div>
<!-- end navbar-collapse -->
</div>
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```

[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=267&ssid=100560&vnf=1)
***
### Header 4: 
![Header v4](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/header4.jpg)
* Split nav
* In sitebuilder, create separate folders for left-side nav items and right-side nav items.
* Logo is always centered on page.
* Has dedicated white logo for desktop, since mobile will be dark logo on white background.

*Version-specific HTML:*
```html
<header class="opt4">
<nav class="navbar navbar-expand-xl hideNav">
<div class="container-fluid">
<a class="navbar-brand" tabindex="-1" href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderColor2x.png" alt="Club logo" width="216"></a>
<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">
<div class="left-menu">UNORDEREDLISTMENUPLUGINHERE</div>
<div class="logo-container"><a href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderWhite2x.png" alt="Club logo" width="216"></a></div>
<div class="right-menu">UNORDEREDLISTMENUPLUGINHERE</div>
</div>
<!-- end navbar-collapse -->
</div>
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=268&ssid=100561&vnf=1)
***
### Header Utility Bar: 
![Header Utility Bar](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/headerutilbar.jpg)
* The utility bar can be placed above any header version (per Design Team).
* Utility bar will sit below the header on mobile, by giving it a flex order of 1.

*Place the HTML immediately inside the `header`, directly above the `nav` element:*
```html
<div class="header-utility-bar">
<div class="welcome">Welcome back, ##MEMNAME##!</div>
<div class="quick-links opt4">UNORDEREDLISTMENUPLUGINHERE</div>
</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=309&ssid=100614&vnf=1)
***