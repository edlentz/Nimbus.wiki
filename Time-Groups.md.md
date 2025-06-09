<html>
<body>
<!--StartFragment--><p data-start="0" data-end="277">In <strong data-start="3" data-end="19">Nimbus Voice</strong> (FreePBX-based), <strong data-start="37" data-end="52">Time Groups</strong> are the <strong data-start="61" data-end="100">building blocks for Time Conditions</strong>. They define <strong data-start="114" data-end="138">specific time ranges</strong> — such as business hours, lunch breaks, weekends, or holidays — that can then be referenced in Time Conditions to route calls accordingly.</p>
<p data-start="279" data-end="378">Think of a <strong data-start="290" data-end="304">Time Group</strong> as a <strong data-start="310" data-end="322">schedule</strong> that tells the system <strong data-start="345" data-end="353">when</strong> something should happen.</p>
<hr data-start="380" data-end="383">
<h2 data-start="385" data-end="412">🧱 What Is a Time Group?</h2>
<p data-start="414" data-end="490">A <strong data-start="416" data-end="430">Time Group</strong> is a reusable set of <strong data-start="452" data-end="466">time rules</strong> that can be applied in:</p>
<ul data-start="492" data-end="560">
<li data-start="492" data-end="513">
<p data-start="494" data-end="513"><strong data-start="494" data-end="513">Time Conditions</strong></p>
</li>
<li data-start="514" data-end="538">
<p data-start="516" data-end="538"><strong data-start="516" data-end="538">Call Flow Controls</strong></p>
</li>
<li data-start="539" data-end="560">
<p data-start="541" data-end="560"><strong data-start="541" data-end="560">Inbound Routing</strong></p>
</li>
</ul>
<p data-start="562" data-end="718">A <strong data-start="564" data-end="582">Time Condition</strong> uses a Time Group to determine whether to route a call to <strong data-start="641" data-end="658">Destination A</strong> (if the time matches) or <strong data-start="684" data-end="701">Destination B</strong> (if it doesn’t).</p>
<hr data-start="720" data-end="723">
<h2 data-start="725" data-end="774">🛠️ How to Create a Time Group in Nimbus Voice</h2>
<ol data-start="776" data-end="845">
<li data-start="776" data-end="815">
<p data-start="779" data-end="815">Go to <strong data-start="785" data-end="815">Applications → Time Groups</strong></p>
</li>
<li data-start="816" data-end="845">
<p data-start="819" data-end="845">Click <strong data-start="825" data-end="845">“Add Time Group”</strong></p>
</li>
</ol>
<hr data-start="847" data-end="850">
<h2 data-start="852" data-end="889">📋 Time Group Configuration Fields</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Field | Description
-- | --
Description | A name for the time group (e.g., Business Hours, Holiday Schedule).
Time Ranges | Define one or more conditions based on:
→ Time Range | Start and end times (e.g., 09:00 - 17:00)
→ Days of the Week | Select specific days (e.g., Monday to Friday)
→ Days of the Month | Optional (e.g., 25 for Christmas)
→ Months | Optional (e.g., December only)
→ Years | Optional (rarely used unless planning far ahead)

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<p data-start="2234" data-end="2331">This makes it easy to reuse a <strong data-start="2264" data-end="2277">"Holiday"</strong> group in multiple Time Conditions across your system.</p>
<hr data-start="2333" data-end="2336">
<h2 data-start="2338" data-end="2369">🔄 Time Group Matching Logic</h2>
<ul data-start="2371" data-end="2577">
<li data-start="2371" data-end="2493">
<p data-start="2373" data-end="2493">If <strong data-start="2376" data-end="2387">any one</strong> of the conditions in a Time Group matches the current time, the <strong data-start="2452" data-end="2492">Time Condition is considered matched</strong>.</p>
</li>
<li data-start="2494" data-end="2577">
<p data-start="2496" data-end="2577">If none match, it defaults to the <strong data-start="2530" data-end="2554">no-match destination</strong> in the Time Condition.</p>
</li>
</ul>
<hr data-start="2579" data-end="2582">
<h2 data-start="2584" data-end="2613">🔐 Tips and Best Practices</h2>
<ul data-start="2615" data-end="2960">
<li data-start="2615" data-end="2694">
<p data-start="2617" data-end="2694">Use <strong data-start="2621" data-end="2649">clear, descriptive names</strong>: <code data-start="2651" data-end="2666">Support Hours</code>, <code data-start="2668" data-end="2681">Lunch Break</code>, <code data-start="2683" data-end="2693">Holidays</code>.</p>
</li>
<li data-start="2695" data-end="2776">
<p data-start="2697" data-end="2776">Group multiple dates (e.g., holidays) in one Time Group for simpler management.</p>
</li>
<li data-start="2777" data-end="2865">
<p data-start="2779" data-end="2865">Use <strong data-start="2783" data-end="2802">Time Conditions</strong> to act on the logic — Time Groups only define the time ranges.</p>
</li>
<li data-start="2866" data-end="2960">
<p data-start="2868" data-end="2960">Combine <strong data-start="2876" data-end="2919">Time Groups + Overrides (Feature Codes)</strong> for manual holiday or emergency control.</p>
</li>
</ul>
<hr data-start="2962" data-end="2965">
<h2 data-start="2967" data-end="2992">🧭 Use Time Groups In:</h2>
<ul data-start="2994" data-end="3126">
<li data-start="2994" data-end="3031">
<p data-start="2996" data-end="3031"><strong data-start="2996" data-end="3015">Time Conditions</strong> (main use case)</p>
</li>
<li data-start="3032" data-end="3055">
<p data-start="3034" data-end="3055"><strong data-start="3034" data-end="3055">Call Flow Control</strong></p>
</li>
<li data-start="3056" data-end="3086">
<p data-start="3058" data-end="3086"><strong data-start="3058" data-end="3086">Inbound Route scheduling</strong></p>
</li>
<li data-start="3087" data-end="3126">
<p data-start="3089" data-end="3126"><strong data-start="3089" data-end="3126">IVR redirection based on schedule</strong></p></li></ul><!--EndFragment-->
</body>
</html>

![image](https://github.com/user-attachments/assets/1fa04407-40b7-4be2-9965-0a89fb76f7a3)
