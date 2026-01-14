## Overview:

**Jump to:**
|[Login 1](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-1)|[Login 1 Dark](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-1-dark)|
| ------------- | ------------- |
|[![Login v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login1.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-1)|[![Login v1 Dark](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login1dark.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-1-dark)|

|[Login 2](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-2)|[Login 3](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-3)|
| ------------- | ------------- |
|[![Login v2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login2.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-2)|[![Login v3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login3.jpg)](https://github.com/clube-fed/essential-templates-bs5/wiki/Login#login-3)|

***

### Login 1:
![Login v1](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login1.jpg)

*Version-specific HTML:*
```html
<div class="login opt1">
<div class="login-bg-img">MINIPAGEPLUGINHERE</div>
<div class="login-wrap">
<div class="login-logo"><a href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderColor.svg" border="0" alt="Club logo"></a></div>
<div class="login-instruct">MINIPAGEPLUGINHERE</div>
<div class="login-inputs">LOGINPLUGINHERE</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=284&ssid=100562&vnf=1)
***
### Login 1 Dark:
![Login v1 Dark](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login1dark.jpg)

*Same exact version as the Login 1 version above; only difference is this one includes `text-white` class on login div.

*Version-specific HTML:*
```html
<div class="login opt1 text-white">
<div class="login-bg-img">MINIPAGEPLUGINHERE</div>
<div class="login-wrap">
<div class="login-logo"><a href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoHeaderColor.svg" border="0" alt="Club logo"></a></div>
<div class="login-instruct">MINIPAGEPLUGINHERE</div>
<div class="login-inputs">LOGINPLUGINHERE</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=285&ssid=100563&vnf=1)
***
### Login 2:
![Login v2](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login2.jpg)

*Version-specific HTML:*
```html
<div class="login opt2">
<div class="login-bg-img">MINIPAGEPLUGINHERE</div>
<div class="login-wrap">
<div class="login-logo"><a href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoLoginColor2x.png" border="0" alt="Club logo"></a></div>
<div class="login-instruct">MINIPAGEPLUGINHERE</div>
<div class="login-inputs">LOGINPLUGINHERE</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=286&ssid=100564&vnf=1)
***
### Login 3:
![Login v3](https://static.clubessential.com/CEFED/_Axis-Website/Sites/SummitParkGolfCountryClub2026/images/githubwiki/login3.jpg)

*Version-specific HTML:*

```html
<div class="login opt3">
<div class="login-bg-img">MINIPAGEPLUGINHERE</div>
<div class="login-wrap">
<div class="login-logo"><a href="LINKTOHOMEPAGE"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/LogoLoginWhite2x.png" border="0" alt="Club logo"></a></div>
<div class="login-instruct">MINIPAGEPLUGINHERE</div>
<div class="login-inputs">LOGINPLUGINHERE</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=287&ssid=100565&vnf=1)
***