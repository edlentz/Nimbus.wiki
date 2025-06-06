<html>
<body>
<!--StartFragment--><p data-start="0" data-end="296">The <strong data-start="4" data-end="16">Calendar</strong> module in <strong data-start="27" data-end="38">FreePBX</strong> allows you to <strong data-start="53" data-end="84">define time-based schedules</strong> using a calendar interface. You can use these calendars to control <strong data-start="152" data-end="202">call routing behavior based on dates and times</strong>—similar to Time Conditions, but with <strong data-start="240" data-end="295">greater flexibility and Google Calendar integration</strong>.</p>
<hr data-start="298" data-end="301">
<h3 data-start="303" data-end="340">📚 Purpose of the Calendar Module</h3>
<p data-start="342" data-end="369">Use the Calendar module to:</p>
<ul data-start="371" data-end="641">
<li data-start="371" data-end="475">
<p data-start="373" data-end="475">Automatically route calls <strong data-start="399" data-end="428">based on scheduled events</strong> (e.g., holidays, meetings, open/closed hours).</p>
</li>
<li data-start="476" data-end="567">
<p data-start="478" data-end="567">Dynamically control <strong data-start="498" data-end="517">Time Conditions</strong>, <strong data-start="519" data-end="541">Call Flow Controls</strong>, or <strong data-start="546" data-end="566">custom dialplans</strong>.</p>
</li>
<li data-start="568" data-end="641">
<p data-start="570" data-end="641"><strong data-start="570" data-end="602">Sync with external calendars</strong> (e.g., Google Calendar or iCal feeds).</p>
</li>
</ul>
<hr data-start="643" data-end="646">
<h3 data-start="648" data-end="671">🔍 Where to Find It</h3>
<p data-start="673" data-end="715"><strong data-start="673" data-end="688">FreePBX GUI</strong> → <strong data-start="691" data-end="700">Admin</strong> → <strong data-start="703" data-end="715">Calendar</strong></p>
<p data-start="717" data-end="770">If you don’t see it, install it via <strong data-start="753" data-end="769">Module Admin</strong>.</p>
<hr data-start="772" data-end="775">
<h3 data-start="777" data-end="798">🧱 Key Components</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Component | Description
-- | --
Local Calendar | Manually create events within FreePBX.
Remote Calendar | Connect to Google Calendar or external .ics/iCal feeds.
Events | Time blocks (appointments, holidays, open/closed periods) that affect call routing.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="2857" data-end="2860">
<h3 data-start="2862" data-end="2890">🔒 Permissions &amp; Control</h3>
<ul data-start="2892" data-end="3052">
<li data-start="2892" data-end="2969">
<p data-start="2894" data-end="2969">Only Admin users (or users with Calendar permissions) can modify calendars.</p>
</li>
<li data-start="2970" data-end="3052">
<p data-start="2972" data-end="3052">Calendars can be reused across multiple Time Conditions for centralized control.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>