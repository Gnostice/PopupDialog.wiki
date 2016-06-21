<p>Recently when we were working with HTML5 Document Viewer component we came across the need to display status messages such as error, information, success, progress, etc. without disturbing the flow and without adding any additional controls onto the viewer component itself. 
We analysed various possibilities and come up with this model where we can keep the look and feel same across all the sub-modules of HTML5 viewer. We also thought of making it a general purpose reusable jQuery library so that anyone can make use of it in their web applications.</p>

<p>PopupDialog library supports the following 5 types of message dialog boxes:</p>
<ul>
<li>WarningMessageBox</li>
<li>InfoMessageBox</li>
<li>SuccessMessageBox</li>
<li>ErrorMessageBox</li>
<li>ProgressPopUpBox</li>
</ul>

<p>The library provides various options to customize the behaviour as per your needs.</p>

<p>PopupDialogs are flexible enough to be displayed at various pre-defined positions on the parent element. </p>
<ul>

<li>TopLeft</li>
<li>TopRight</li>
<li>BottomLeft</li>
<li>BottomRight</li>
<li>Center</li>
</ul>

<pre class="nlpre">

var warningMessageBox = new gnostice.WarningMessageBox(parentDivObj, "This is a warning message box", true);
warningMessageBox.show(gnostice.Position.CENTER);

</pre>  

<p>In constructor a boolean value decides whether to fade parent content.</p>


<p>hide() method of the popup box takes duration as the parameter. <i>duration</i> determines how long the animation will run.</p>

<pre class="nlpre">

var warningMessageBox = new gnostice.WarningMessageBox(parentDivObj, "This is a warning message box", true);
warningMessageBox.show(gnostice.Position.CENTER);
setTimeout(function () {warningMessageBox.hide()}, 1000);
</pre>  


<p>You can execute and see the PopupDialog library live on:  <a href=" https://jsfiddle.net/Shivaranjini/p45y0pg8/" target="_blank">JSFiddle</a></p>

<p> You can download the source from <a href="https://github.com/Gnostice/PopupDialog" target="_blank">GitHub</a> repo.</p>

