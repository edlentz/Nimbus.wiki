<html>
<body>
<!--StartFragment--><p data-start="0" data-end="250"><strong data-start="16" data-end="37">Misc Applications</strong> is a module that allows administrators to create <strong data-start="87" data-end="134">custom dialable feature codes or extensions</strong> that route calls to <strong data-start="155" data-end="191">any internal FreePBX destination</strong>—such as queues, IVRs, announcements, custom contexts, etc.</p>
<hr data-start="252" data-end="255">
<h3 data-start="257" data-end="292">🔍 Purpose of Misc Applications</h3>
<p data-start="294" data-end="321">It's used when you want to:</p>
<ul data-start="323" data-end="577">
<li data-start="323" data-end="392">
<p data-start="325" data-end="392">Create <strong data-start="332" data-end="353">custom extensions</strong> that trigger certain FreePBX features.</p>
</li>
<li data-start="393" data-end="497">
<p data-start="395" data-end="497">Create <strong data-start="402" data-end="425">non-user extensions</strong> that route calls to a destination (e.g., a queue or a custom dialplan).</p>
</li>
<li data-start="498" data-end="577">
<p data-start="500" data-end="577">Assign <strong data-start="507" data-end="527">internal numbers</strong> to destinations that otherwise wouldn't have one.</p>
</li>
</ul>
<hr data-start="579" data-end="582">
<h3 data-start="584" data-end="606">✅ Common Use Cases</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Example | Description
-- | --
9001 → IVR | Assign extension 9001 to an IVR so users can dial it directly.
3100 → Custom App | Dial 3100 to trigger a custom Asterisk dialplan.
7777 → Ring Group | Route to a ring group or announcement for testing.
6666 → FMFM | Create a direct dial-in path to a Follow Me sequence.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="968" data-end="971">
<h3 data-start="973" data-end="1014">🔧 How to Configure Misc Applications</h3>
<ol data-start="1016" data-end="1402">
<li data-start="1016" data-end="1085">
<p data-start="1019" data-end="1085">Go to <strong data-start="1025" data-end="1041">Applications</strong> → <strong data-start="1044" data-end="1065">Misc Applications</strong> in the FreePBX GUI.</p>
</li>
<li data-start="1086" data-end="1120">
<p data-start="1089" data-end="1120">Click <strong data-start="1095" data-end="1119">Add Misc Application</strong>.</p>
</li>
<li data-start="1121" data-end="1358">
<p data-start="1124" data-end="1142">Fill out the form:</p>
<ul data-start="1146" data-end="1358">
<li data-start="1146" data-end="1192">
<p data-start="1148" data-end="1192"><strong data-start="1148" data-end="1163">Description</strong>: A label for your reference.</p>
</li>
<li data-start="1196" data-end="1254">
<p data-start="1198" data-end="1254"><strong data-start="1198" data-end="1214">Feature Code</strong>: The dialable extension (e.g., <code data-start="1246" data-end="1252">7000</code>).</p>
</li>
<li data-start="1258" data-end="1358">
<p data-start="1260" data-end="1358"><strong data-start="1260" data-end="1275">Destination</strong>: Where to send the call (e.g., an IVR, Queue, Ring Group, Custom Extension, etc.).</p>
</li>
</ul>
</li>
<li data-start="1359" data-end="1402">
<p data-start="1362" data-end="1402">Click <strong data-start="1368" data-end="1378">Submit</strong>, then <strong data-start="1385" data-end="1401">Apply Config</strong>.</p>
</li>
</ol>
<hr data-start="1404" data-end="1407">
<h3 data-start="1409" data-end="1467">📌 Example: Create Internal Extension to Access an IVR</h3>
<p data-start="1469" data-end="1564">Let’s say you have an IVR named “Main IVR” and want it accessible by dialing <code data-start="1546" data-end="1552">7000</code> internally:</p>
<ul data-start="1566" data-end="1729">
<li data-start="1566" data-end="1595">
<p data-start="1568" data-end="1595">Go to <strong data-start="1574" data-end="1595">Misc Applications</strong></p>
</li>
<li data-start="1596" data-end="1628">
<p data-start="1598" data-end="1628">Click <strong data-start="1604" data-end="1628">Add Misc Application</strong></p>
</li>
<li data-start="1629" data-end="1657">
<p data-start="1631" data-end="1657">Description: <code data-start="1644" data-end="1657">IVR Dial-In</code></p>
</li>
<li data-start="1658" data-end="1680">
<p data-start="1660" data-end="1680">Feature Code: <code data-start="1674" data-end="1680">7000</code></p>
</li>
<li data-start="1681" data-end="1710">
<p data-start="1683" data-end="1710">Destination: IVR → Main IVR</p>
</li>
<li data-start="1711" data-end="1729">
<p data-start="1713" data-end="1729">Submit and Apply</p>
</li>
</ul>
<p data-start="1731" data-end="1786">Now any internal user can dial <code data-start="1762" data-end="1768">7000</code> to reach the IVR.</p>
<!--EndFragment-->
</body>
</html>

![image](https://github.com/user-attachments/assets/d0619f61-f0a0-46fd-b777-da8d8ab00df6)

