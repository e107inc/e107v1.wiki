---
title: Google analytics
permalink: /Google_analytics/
---

Here is some information on adding Google's Analytics code to your e107 website.

When you've signed up for your account and entered the domain, you're provided with some html calling javascript.

<script src="<nowiki>
<http://www.google-analytics.com/urchin.js></nowiki>" type="text/javascript"&gt;

</script>
<script type="text/javascript">
_uacct = "UA-282XXX-2"; urchinTracker();

</script>
**NOTE**: *in all examples "UA-282XXX-2" is used; replace it by your own personal code that Google Analytics has provided.*

**Google suggests:**

`Copy and paste the code segment into the bottom of your content,`
`immediately before the `

</body>
tag of each page you are planning to track.

To do this with e107 would require 'hacking the core'. Basically making a permanent change to files that can be updated in the future, meaning you'd have to make the changes every time you update.

McFly suggested a better way: make the changes to your theme.php only:

`function theme_foot() {`
`echo "`

<script src=\"<nowiki>
<http://www.google-analytics.com/urchin.js></nowiki>\\" type=\\"text/javascript\\"&gt;

</script>
<script type=\"text/javascript\">
_uacct = \\"UA-282XXX-2\\"; urchinTracker();

</script>
";

`}`

All the code is correctly escaped, you'll just need to copy and paste it, then replace the UA code with your own personal Google Analytics code.

This will place the code directly before the

</body>
tag. This is the best option as the tracking code needs to be loaded at the end of your page content.

Insert the following code at the end of your theme.php

`// [google analytics code]`
`function theme_foot() { etc..`

Alternatively if you don't feel comfortable editing your theme files, or if many themes are in use on your site, you could paste the Google Analytics code into a custom menu.

If you already have a custom menu in use, add the code given by Google to the bottom of that menu and it will be added.

The code above works great for the previous version of analytics tracking. This is the updated code for Google Analytics 2.0:

`function theme_foot() {`
`echo "`

<script type=\"text/javascript\">
`var gaJsHost = ((\"`[`https:\`](https:\)`" == document.location.protocol) ? \"https://ssl.\" : \"http://www.\");`
`document.write(unescape(\"%3Cscript src='\" + gaJsHost + \"google-analytics.com/ga.js' type='text/javascript'%3E%3C/script%3E\"));`

</script>
<script type=\"text/javascript\">
`var pageTracker = _gat._getTracker(\"UA-282XXX-2\");`
`pageTracker._initData();`
`pageTracker._trackPageview();`

</script>
";

`}`

### e107 Google Analytics Integration Video Tutorial

{{\#ev:youtube|MHYOFzWmqbs}}

By Spinning Planet

[Category:HOWTOs](/Category:HOWTOs "wikilink") [Category:FAQ](/Category:FAQ "wikilink")