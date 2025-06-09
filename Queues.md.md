<html>
<body>
<!--StartFragment--><h2 data-start="269" data-end="291">🎯 What Is a Queue?</h2>
<p data-start="293" data-end="489">A <strong data-start="295" data-end="304">Queue</strong> acts like a virtual "waiting room" for callers. It distributes incoming calls to a group of agents (extensions), using rules such as ring order, agent availability, or caller priority.</p>
<hr data-start="491" data-end="494">
<h2 data-start="496" data-end="518">🧱 Typical Use Case</h2>
<ul data-start="520" data-end="738">
<li data-start="520" data-end="553">
<p data-start="522" data-end="553">A customer calls your business.</p>
</li>
<li data-start="554" data-end="594">
<p data-start="556" data-end="594">Call is routed to the <strong data-start="578" data-end="593">Sales Queue</strong>.</p>
</li>
<li data-start="595" data-end="677">
<p data-start="597" data-end="677">If no agent is available, the caller hears hold music or position announcements.</p>
</li>
<li data-start="678" data-end="738">
<p data-start="680" data-end="738">When an agent becomes available, the call is sent to them.</p>
</li>
</ul>
<hr data-start="740" data-end="743">
<h2 data-start="745" data-end="799">🛠️ How to Create a Queue in FreePBX (Step-by-Step)</h2>
<ol data-start="801" data-end="869">
<li data-start="801" data-end="844">
<p data-start="804" data-end="844"><strong data-start="804" data-end="820">Navigate to:</strong> <code data-start="821" data-end="844">Applications → Queues</code></p>
</li>
<li data-start="845" data-end="869">
<p data-start="848" data-end="869">Click <strong data-start="854" data-end="869">“Add Queue”</strong></p>
</li>
</ol>
<hr data-start="871" data-end="874">
<h2 data-start="876" data-end="910">📋 Key Queue Settings Explained</h2>
<h3 data-start="912" data-end="945">🔹 <strong data-start="919" data-end="945">General Queue Settings</strong></h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Setting | Description
-- | --
Queue Number | Internal extension number (e.g., 6001) — used for dial-in or routing.
Queue Name | Descriptive name (e.g., SupportQueue).
Queue Password | Optional — requires agents to enter a PIN to join the queue.
CID Name Prefix | Adds prefix to caller ID (e.g., [Support] John Doe).
Static Agents | List of permanent agent extensions (e.g., 1001, 1002).
Dynamic Members | Agents who log in/out using feature codes (e.g., *45).

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="3396" data-end="3399">
<h2 data-start="3401" data-end="3445">🧑‍💼 Agent Login/Logout (Dynamic Agents)</h2>
<p data-start="3447" data-end="3465">Use feature codes:</p>
<ul data-start="3467" data-end="3582">
<li data-start="3467" data-end="3513">
<p data-start="3469" data-end="3513"><strong data-start="3469" data-end="3478"><code data-start="3471" data-end="3476">*45</code></strong> – Log in/out of the queue (toggle)</p>
</li>
<li data-start="3514" data-end="3547">
<p data-start="3516" data-end="3547"><strong data-start="3516" data-end="3525"><code data-start="3518" data-end="3523">*46</code></strong> – Pause/unpause agent</p>
</li>
<li data-start="3548" data-end="3582">
<p data-start="3550" data-end="3582"><strong data-start="3550" data-end="3559"><code data-start="3552" data-end="3557">*47</code></strong> – Agent callback login</p>
</li>
</ul>
<p data-start="3584" data-end="3661">Agents can also log in using the <strong data-start="3617" data-end="3647">Queue Agent Panel (Q-Xact)</strong> if installed.</p>
<hr data-start="3663" data-end="3666">
<h2 data-start="3668" data-end="3688">🔐 Best Practices</h2>
<ul data-start="3690" data-end="4047">
<li data-start="3690" data-end="3771">
<p data-start="3692" data-end="3771">Use <strong data-start="3696" data-end="3715">ring strategies</strong> that balance load (e.g., <code data-start="3741" data-end="3754">leastrecent</code>, <code data-start="3756" data-end="3769">fewestcalls</code>).</p>
</li>
<li data-start="3772" data-end="3831">
<p data-start="3774" data-end="3831">Set a <strong data-start="3780" data-end="3807">reasonable wrap-up time</strong> to avoid agent burnout.</p>
</li>
<li data-start="3832" data-end="3909">
<p data-start="3834" data-end="3909">Use <strong data-start="3838" data-end="3864">periodic announcements</strong> and hold music to improve caller experience.</p>
</li>
<li data-start="3910" data-end="3963">
<p data-start="3912" data-end="3963">Monitor with <strong data-start="3925" data-end="3952">Reports → Queue Reports</strong> for stats.</p>
</li>
<li data-start="3964" data-end="4047">
<p data-start="3966" data-end="4047">Combine with <strong data-start="3979" data-end="3998">Time Conditions</strong> to route calls to different queues during hours.</p>
</li>
</ul>
<hr data-start="4049" data-end="4052">
<h2 data-start="4054" data-end="4076">🧪 Example Scenario</h2>
<p data-start="4078" data-end="4153"><strong data-start="4078" data-end="4086">Goal</strong>: Build a Support Queue with 3 agents and ring all of them at once.</p>
<ol data-start="4155" data-end="4500">
<li data-start="4155" data-end="4200">
<p data-start="4158" data-end="4200">Go to <code data-start="4164" data-end="4199">Applications → Queues → Add Queue</code>.</p>
</li>
<li data-start="4201" data-end="4360">
<p data-start="4204" data-end="4208">Set:</p>
<ul data-start="4212" data-end="4360">
<li data-start="4212" data-end="4234">
<p data-start="4214" data-end="4234">Queue Number: <code data-start="4228" data-end="4234">6000</code></p>
</li>
<li data-start="4238" data-end="4261">
<p data-start="4240" data-end="4261">Queue Name: <code data-start="4252" data-end="4261">Support</code></p>
</li>
<li data-start="4265" data-end="4291">
<p data-start="4267" data-end="4291">Ring Strategy: <code data-start="4282" data-end="4291">ringall</code></p>
</li>
<li data-start="4295" data-end="4334">
<p data-start="4297" data-end="4334">Static Agents: <code data-start="4312" data-end="4318">1001</code>, <code data-start="4320" data-end="4326">1002</code>, <code data-start="4328" data-end="4334">1003</code></p>
</li>
<li data-start="4338" data-end="4360">
<p data-start="4340" data-end="4360">Max Wait Time: <code data-start="4355" data-end="4360">300</code></p>
</li>
</ul>
</li>
<li data-start="4361" data-end="4462">
<p data-start="4364" data-end="4373">Optional:</p>
<ul data-start="4377" data-end="4462">
<li data-start="4377" data-end="4409">
<p data-start="4379" data-end="4409">Music on Hold: <code data-start="4394" data-end="4409">Support-Music</code></p>
</li>
<li data-start="4413" data-end="4462">
<p data-start="4415" data-end="4462">Periodic Announce: <code data-start="4434" data-end="4462">“Please stay on the line…”</code></p>
</li>
</ul>
</li>
<li data-start="4463" data-end="4500">
<p data-start="4466" data-end="4500">Set Failover: <code data-start="4480" data-end="4491">Voicemail</code> or <code data-start="4495" data-end="4500">IVR</code></p></li></ol><!--EndFragment-->
</body>
</html>