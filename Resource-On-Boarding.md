
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
<HEAD>
<TITLE>Creating a Dynamic TOC sample</TITLE>
<LINK REL="stylesheet" HREF="/workshop/samples/samples.css" TYPE="text/css">
<STYLE>
BODY                 { font-size:95%; font-family:arial; }
UL                   { cursor: hand; }
UL LI                { display: none;font: 90%;list-style: square; }
UL.showList LI       { display: block; }
.defaultStyles UL    { color: black; }
UL.defaultStyles LI  { display: none; }
</STYLE>
</HEAD>
<!--TOOLBAR_START-->
<!--TOOLBAR_EXEMPT-->
<!--TOOLBAR_END-->
<BODY onselectstart="event.returnValue=false;"  >


<H2>Example: Expanding Table of Contents</H2>
<!-- This code takes advantage of event bubbling by cancelling the onselectstart 
event on the container instead of on each UL. -->

<UL onclick="this.className='showList';" 
	ondblclick="this.className='defaultStyles';"
    onmouseover="this.style.color='red';"
	onmouseout="this.style.color='black'">Part I: DHTML Text Features
    <LI><A HREF="about:blank.htm">Activating Text in Response to User Actions</A>
    <LI><A HREF="about:blank.htm">Showing Text on Demand Using the CSS <B>DISPLAY</B> Attribute</A>
    <LI><A HREF="about:blank.htm">Animating Text by Character and Whole Words</A>
</UL>
<UL onclick="this.className='showList';" 
    ondblclick="this.className='defaultStyles';"
    onmouseover="this.style.color='red';"
	onmouseout="this.style.color='black'">Part II: Filter Effects
    <LI><A HREF="about:blank.htm">Creating Interpage Transitions</A>
    <LI><A HREF="about:blank.htm">Layering Graphical Objects</A>
    <LI><A HREF="about:blank.htm">Using Paths to Create Flying Text</A>
    <LI><A HREF="about:blank.htm">Generating Sliding Text with CSS Positioning</A> 
</UL>
<UL onclick="this.className='showList';" 
    ondblclick="this.className='defaultStyles';"
	onmouseover="this.style.color='red';"
	onmouseout="this.style.color='black'">Part III: Conclusion
    <LI><A HREF="about:blank.htm">Closing Remarks</A>
</UL>


<p class="viewsource">To view the source code, right-click this page and choose View Source from the shortcut menu that appears.</p>
<!-- Copyright -->
<A class="copyright" HREF="http://www.microsoft.com/isapi/gomscom.asp?TARGET=/info/cpyright.htm" TARGET="_top"> 
&copy; 2007 Microsoft Corporation. All rights reserved. Terms of use.
</A>
</BODY>
</HTML>