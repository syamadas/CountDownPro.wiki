DHTML Easy Countdown Pro — v1.53 
For a full list of features and install instructions see [http://andrewu.co.uk/clj/countdown/pro/](http://andrewu.co.uk/clj/countdown/pro/)

Summary

A free DHTML counter that is designed to be the advanced version of the popular DHTML Easy Countdown. This advanced version supports a wide range of customizations including a number of actions when a counter reaches zero.

Features
Easy to use; No need to edit any Javascript at all, only needs simple HTML
Multiple counters: Supports multiple counters per webpage
The counter always stays in step with the computers clock and won't “tick” any faster or slower
Each counter can be styled independently through CSS
It's accessible to everyone. Users without javascript still get to see the date that is being counted down to, so no information is lost for those users that either choose not to have javascript enabled, or that don't have that capability because they use special-needs web browsers, etc.
Optionally display a message if the counter reaches zero
Optionally redirect to another webpage if the counter reaches zero
Optionally invoke a JavaScript function of your choosing when the counter reaches zero
Optionally play audio content (customizable mime-type) if the counter reaches zero
Customizable "day", "hour", "minute" and "second" unit labels including support for plural units and optional white space (or other content) before the number or after after the unit text
Customizable digit display, allows optional padding with zeros to allow display formats such as "00:00:00"
Optionally hide digits and unit label text if the digit reads zero, allowing display formats such as "1 day, 30 seconds"
Optionally re-style the counter if the counter reads zero
Instruct the script to use the web servers value of UTC time (requires a server-side language)
All of these options/customizations apply to individual counters, so you can have multiple counters per page and customize them all independently.

Big List Of All Available Meta Tags
In summary, here is the complete list of supported meta tags. The "X" should be replaced with the number of the countdown timer as explained by the naming convention outlined in the basic version. The values of the content attributes have been populated with the default settings as pre-programmed into the script. If you wanted to reproduce the default settings by explicitly writing your own meta tags, this is what they would look like. So, if you don't specify any meta tags of your own then these are the values used to display the countdown timer. If you don't want a given value then simply add your own version of the meta tag to your webpage as already described in the above examples, any meta tags you specify will override these defaults.

`<meta scheme="countdownX" name="d_mindigits"    content="1">
<meta scheme="countdownX" name="d_unit"         content=" day">
<meta scheme="countdownX" name="d_units"        content=" days">
<meta scheme="countdownX" name="d_before"       content="">
<meta scheme="countdownX" name="d_after"        content=" ">
<meta scheme="countdownX" name="d_hidezero"     content="0">
<meta scheme="countdownX" name="h_mindigits"    content="2">
<meta scheme="countdownX" name="h_unit"         content="h">
<meta scheme="countdownX" name="h_units"        content="h">
<meta scheme="countdownX" name="h_before"       content="">
<meta scheme="countdownX" name="h_after"        content=" ">
<meta scheme="countdownX" name="h_hidezero"     content="0">
<meta scheme="countdownX" name="m_mindigits"    content="2">
<meta scheme="countdownX" name="m_unit"         content="m">
<meta scheme="countdownX" name="m_units"        content="m">
<meta scheme="countdownX" name="m_before"       content="">
<meta scheme="countdownX" name="m_after"        content=" ">
<meta scheme="countdownX" name="m_hidezero"     content="0">
<meta scheme="countdownX" name="s_mindigits"    content="2">
<meta scheme="countdownX" name="s_unit"         content="s">
<meta scheme="countdownX" name="s_units"        content="s">
<meta scheme="countdownX" name="s_before"       content="">
<meta scheme="countdownX" name="s_after"        content=" ">
<meta scheme="countdownX" name="s_hidezero"     content="0">
<meta scheme="countdownX" name="servertime"     content="">
<meta scheme="countdownX" name="event_msg"      content="">
<meta scheme="countdownX" name="event_audio_src"        content="">
<meta scheme="countdownX" name="event_audio_mimetype"   content="">
<meta scheme="countdownX" name="event_redirecturl"      content="">
<meta scheme="countdownX" name="event_functionhandler"  content="">
`
