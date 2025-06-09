<html>
<body>
<!--StartFragment--><p data-start="0" data-end="239">In <strong data-start="3" data-end="14">FreePBX</strong>, <strong data-start="16" data-end="37">Misc Destinations</strong> are a simple but powerful feature that allows you to create a <strong data-start="100" data-end="168">named shortcut to an external number or internal dialable number</strong> that doesn't already exist as a native destination in FreePBX modules.</p>
<hr data-start="241" data-end="244">
<h2 data-start="246" data-end="279">🧭 What is a Misc Destination?</h2>
<ul data-start="281" data-end="582">
<li data-start="281" data-end="447">
<p data-start="283" data-end="447">A <strong data-start="285" data-end="305">Misc Destination</strong> is a manually defined phone number or dial string (e.g., a PSTN number or custom extension) that can be used as a <strong data-start="420" data-end="446">target in call routing</strong>.</p>
</li>
<li data-start="448" data-end="582">
<p data-start="450" data-end="582">Think of it as a <strong data-start="467" data-end="488">custom speed dial</strong> that other FreePBX modules (like IVRs, inbound routes, ring groups, etc.) can route calls to.</p>
</li>
</ul>
<hr data-start="584" data-end="587">
<h2 data-start="589" data-end="611">🧱 Common Use Cases</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Use Case | Example
-- | --
Call external mobile number from IVR | Route option 9 in IVR to a manager’s cell number.
Route to legacy analog system | Dial a number that reaches a different PBX or external system.
Inter-PBX call routing | Send calls to another PBX via SIP trunk.
Special service numbers | Route to emergency or utility numbers.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<ol start="3" data-start="1378" data-end="1424">
<li data-start="1378" data-end="1424">
<p data-start="1381" data-end="1424">Click <strong data-start="1387" data-end="1397">Submit</strong> and then <strong data-start="1407" data-end="1423">Apply Config</strong>.</p>
</li>
</ol>
<hr data-start="1426" data-end="1429">
<h2 data-start="1431" data-end="1460">🔗 Using Misc Destinations</h2>
<p data-start="1462" data-end="1520">Once created, your Misc Destination becomes selectable in:</p>
<ul data-start="1522" data-end="1624">
<li data-start="1522" data-end="1545">
<p data-start="1524" data-end="1545">IVR destination lists</p>
</li>
<li data-start="1546" data-end="1562">
<p data-start="1548" data-end="1562">Inbound Routes</p>
</li>
<li data-start="1563" data-end="1576">
<p data-start="1565" data-end="1576">Ring Groups</p>
</li>
<li data-start="1577" data-end="1594">
<p data-start="1579" data-end="1594">Time Conditions</p>
</li>
<li data-start="1595" data-end="1603">
<p data-start="1597" data-end="1603">Queues</p>
</li>
<li data-start="1604" data-end="1624">
<p data-start="1606" data-end="1624">Call Flow Controls</p>
</li>
</ul>
<h3 data-start="1626" data-end="1638">Example:</h3>
<ul data-start="1639" data-end="1805">
<li data-start="1639" data-end="1732">
<p data-start="1641" data-end="1732">In an <strong data-start="1647" data-end="1654">IVR</strong>, for option "9", you set destination to: <code data-start="1696" data-end="1731">Misc Destination → Manager Mobile</code>.</p>
</li>
<li data-start="1733" data-end="1805">
<p data-start="1735" data-end="1805">When the caller presses 9, the system dials the mobile number you set.</p>
</li>
</ul>
<hr data-start="1807" data-end="1810">
<h2 data-start="1812" data-end="1833">🛠️ Advanced Notes</h2>
<ul data-start="1835" data-end="2177">
<li data-start="1835" data-end="1925">
<p data-start="1837" data-end="1925">The number you dial must match the dial pattern your outbound route or trunk can handle.</p>
</li>
<li data-start="1926" data-end="2081">
<p data-start="1928" data-end="1976">If you're dialing an external number, make sure:</p>
<ul data-start="1979" data-end="2081">
<li data-start="1979" data-end="2046">
<p data-start="1981" data-end="2046">Your trunk allows the dialed format (e.g., 10-digit vs 11-digit).</p>
</li>
<li data-start="2049" data-end="2081">
<p data-start="2051" data-end="2081">The outbound route matches it.</p>
</li>
</ul>
</li>
<li data-start="2082" data-end="2177">
<p data-start="2084" data-end="2177">You can use custom dialplan codes (e.g., <code data-start="2125" data-end="2130">*28</code>) if they exist in your extensions_custom.conf.</p>
</li>
</ul>
<hr data-start="2179" data-end="2182">
<h2 data-start="2184" data-end="2206">⚠️ Gotchas to Avoid</h2>
<ul data-start="2208" data-end="2413">
<li data-start="2208" data-end="2294">
<p data-start="2210" data-end="2294">If the dialed number doesn’t match an existing outbound route pattern, it will fail.</p>
</li>
<li data-start="2295" data-end="2345">
<p data-start="2297" data-end="2345">Always test the Misc Destination after creation.</p>
</li>
<li data-start="2346" data-end="2413">
<p data-start="2348" data-end="2413">Label Misc Destinations clearly — they show up in many dropdowns.</p>
</li>
</ul>
<hr data-start="2415" data-end="2418">
<h2 data-start="2420" data-end="2442">🔁 Example Scenario</h2>
<p data-start="2444" data-end="2508"><strong data-start="2444" data-end="2452">Goal</strong>: Pressing "9" in an IVR calls the company CEO’s mobile.</p>
<ol data-start="2510" data-end="2763">
<li data-start="2510" data-end="2608">
<p data-start="2513" data-end="2552">Go to <strong data-start="2519" data-end="2540">Misc Destinations</strong> and create:</p>
<ul data-start="2556" data-end="2608">
<li data-start="2556" data-end="2583">
<p data-start="2558" data-end="2583">Description: <code data-start="2571" data-end="2583">CEO Mobile</code></p>
</li>
<li data-start="2587" data-end="2608">
<p data-start="2589" data-end="2608">Dial: <code data-start="2595" data-end="2608">08123456789</code></p>
</li>
</ul>
</li>
<li data-start="2609" data-end="2653">
<p data-start="2612" data-end="2653">In <strong data-start="2615" data-end="2637">Applications → IVR</strong>, edit your IVR.</p>
</li>
<li data-start="2654" data-end="2737">
<p data-start="2657" data-end="2684">Under keypress "9", select:</p>
<ul data-start="2688" data-end="2737">
<li data-start="2688" data-end="2737">
<p data-start="2690" data-end="2737"><strong data-start="2690" data-end="2737">Destination → Misc Destination → CEO Mobile</strong></p>
</li>
</ul>
</li>
<li data-start="2738" data-end="2763">
<p data-start="2741" data-end="2763">Save and Apply Config.</p>
</li>
</ol>
<p data-start="2765" data-end="2773">Done! 🎉</p><!--EndFragment-->
</body>
</html>