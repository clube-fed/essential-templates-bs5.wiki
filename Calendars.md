## Overview:


**Jump to:** 
|[Calendar 1](https://github.com/clube-fed/essential-templates-bs5/wiki/Calendars#calendar-1)|[Calendar 2](https://github.com/clube-fed/essential-templates-bs5/wiki/Calendars#calendar-2)|[Calendar 3](https://github.com/clube-fed/essential-templates-bs5/wiki/Calendars#calendar-3)|
| ------------- | ------------- | ------------- |
|[![Calendar 1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cal1.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Calendars#calendar-1)|[![Calendar 2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cal2.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Calendars#calendar-2)|[![Calendar 3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cal3.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Calendars#calendar-3)|
 
Archived: [Bootstrap 4 Calendars](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars)
***

### Calendar 1:
![Calendar v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cal1.jpg)

*Version-specific HTML:*
```html
<div class="container one-column">
<div class="row justify-content-center">
<div class="col">
<div class="calendar opt1">
<div class="priv-hm-title">Upcoming Featured Events</div>
<a class="view-all-link float-lg-end" href="FULLCALENDARURL">View Full Calendar</a>CALENDARPLUGINHERE</div>
<!-- end calendar --></div>
</div>
</div>
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<a class="event-link" href="##LINKTOEVENT##">
<div class="event-date">##EVENTDATE##</div>
<div class="event-image">##EVENTIMAGE## DEFAULTTHUMBNAILIMAGEHERE</div>
<div class="event-info">
<div class="event-title">##TITLE##</div>
<div class="event-cta">Event Details<span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt1 [id$="EventsWrapper"] > div').each(function(){
    $j(this).contents().unwrap();
});    
$j('.calendar.opt1 [id$="EventsWrapper"] > a').each(function(){
    $j('.event-image', this).css('background-image', "url("+ $j('.event-image img', this).attr("src") +")");
    //var eventTitle = $j('.event-title',this).text();
    //$j( '.event-image img:first-child', this ).attr('alt',eventTitle);
    $j( '.event-image img', this ).attr('alt','');
    $j( '.event-image img + img', this ).attr('aria-hidden','true').attr('alt','');
});
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=307&ssid=100612&vnf=1)

***
### Calendar 2:
![Calendar v2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cal2.jpg)

*Version-specific HTML:*
```html
<div class="calendar opt2">
[CALENDAR PLUGIN HERE]
</div>
<!-- end calendar -->
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<a class="event-link" href="##LINKTOEVENT##">
<div class="event-image">##EVENTIMAGE## DEFAULTTHUMBNAILIMAGEHERE</div>
<div class="event-info">
<div class="event-date"><span class="nc-icon-outline ui-1_calendar-57"></span>##EVENTDATE##</div>
<div class="event-title">##TITLE##</div>
</div>
</a>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt2 [id$="EventsWrapper"] > div').each(function(){
    $j(this).contents().unwrap();
});  
$j('.calendar.opt2 [id$="EventsWrapper"] > a').each(function(){
    // $j('.event-image', this).css('background-image', "url("+ $j('.event-image img', this).attr("src") +")");
    //var eventTitle = $j('.event-title',this).text();
    //$j( '.event-image img:first-child', this ).attr('alt',eventTitle);
    $j( '.event-image img', this ).attr('alt','');
    $j( '.event-image img + img', this ).attr('aria-hidden','true').attr('alt','');
});
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=308&ssid=100613&vnf=1)

*Two Column HTML*
```html
<div class="container-xl two-column" id="main">
<div class="row justify-content-center">
<div class="col-lg-4 order-lg-last mb-5">
<div class="border quick-links opt2">MENUPLUGINHERE</div>
<div class="border text-center">MINIPAGEPLUGINHERE</div>
</div>
<div class="col-lg-8">
<div class="calendar opt2">CALENDARPLUGINHERE</div>
<!-- end calendar -->
</div>
</div>
</div>
```
***
### Calendar 3:
![Calendar v3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/cal3.jpg)

*Version-specific HTML:*
```html
<div class="container-fluid" id="main">
<div class="row justify-content-center">
<div class="col">
<div class="calendar opt3">
<div class="priv-hm-title">Upcoming Featured Events</div>
<a class="view-all-link" href="VIEWFULLCALENDARURL">View Full Calendar</a>CALENDARPLUGINHERE</div>
<!-- end calendar -->
</div>
</div>
</div>
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<a class="event-link" href="##LINKTOEVENT##">
<div class="event-image">##EVENTIMAGE## DEFAULTTHUMBNAILIMAGEHERE
<div class="event-date">##EVENTDATE##</div>
</div>
<div class="event-info">
<div class="event-title">##TITLE##</div>
<div class="event-cta"><span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt3 [id$="EventsWrapper"] > div').each(function(){
    $j(this).contents().unwrap();
});
$j('.calendar.opt3 [id$="EventsWrapper"] > a').each(function () {
    // $j('.event-image', this).css('background-image', "url(" + $j('.event-image img', this).attr("src") + ")");
    //var eventTitle = $j('.event-title',this).text();
    //$j( '.event-image img:first-child', this ).attr('alt',eventTitle);
    $j('.event-image img', this).attr('alt', '');
    $j('.event-image img + img', this).attr('aria-hidden', 'true').attr('alt', '');
});
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=309&ssid=100614&vnf=1)
***