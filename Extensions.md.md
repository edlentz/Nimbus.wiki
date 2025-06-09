![image](https://github.com/user-attachments/assets/561dad63-53dc-44bd-afbc-9ee44933ff60)

<html>
<body>
<!--StartFragment--><p data-start="0" data-end="269">The <strong data-start="4" data-end="22">Extension Page</strong> in <strong data-start="26" data-end="37">FreePBX</strong> is where you configure and manage user endpoints (i.e., phones or softphones). This page is critical because it defines how each extension behaves in your PBX system, including SIP credentials, voicemail, call forwarding, and more.</p>
<p data-start="271" data-end="345">Below is a step-by-step explanation of the <strong data-start="314" data-end="333">Extensions Page</strong> in FreePBX:</p>
<hr data-start="347" data-end="350">
<h3 data-start="352" data-end="388">📍 Accessing the Extensions Page</h3>
<ol data-start="390" data-end="471">
<li data-start="390" data-end="425">
<p data-start="393" data-end="425">Log in to <strong data-start="403" data-end="424">FreePBX Admin GUI</strong>.</p>
</li>
<li data-start="426" data-end="471">
<p data-start="429" data-end="471">Navigate to <strong data-start="441" data-end="470">Applications → Extensions</strong>.</p>
</li>
</ol>
<hr data-start="473" data-end="476">
<h3 data-start="478" data-end="519">🧩 Key Sections of the Extension Page</h3>
<p data-start="521" data-end="601">When creating or editing an extension, you'll encounter several tabs and fields:</p>
<hr data-start="603" data-end="606">
<h2 data-start="608" data-end="643">1. <strong data-start="614" data-end="632">User Extension</strong> (Main Tab)</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Field | Description
-- | --
User Extension | The numeric ID for the extension (e.g., 1001). This is what the user dials.
Display Name | The full name of the user (e.g., John Doe). This appears on the phone's caller ID and dashboard.
CID Num Alias | Optional. If set, replaces the displayed Caller ID Number.
Secret | The SIP password for registration. Strong passwords are recommended.
Outbound CID | The number presented for outbound calls. Can be formatted like “John” <1234567890>.
Device | Usually set to Generic SIP Device or Generic PJSIP Device. Important for selecting SIP channel driver.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="2752" data-end="2755">
<h2 data-start="2757" data-end="2787">5. <strong data-start="2763" data-end="2787">Other Important Tabs</strong></h2>
<ul data-start="2789" data-end="3031">
<li data-start="2789" data-end="2836">
<p data-start="2791" data-end="2836"><strong data-start="2791" data-end="2798">Fax</strong>: Enable fax detection or virtual fax.</p>
</li>
<li data-start="2837" data-end="2905">
<p data-start="2839" data-end="2905"><strong data-start="2839" data-end="2857">Call Recording</strong>: Configure inbound/outbound recording behavior.</p>
</li>
<li data-start="2906" data-end="2963">
<p data-start="2908" data-end="2963"><strong data-start="2908" data-end="2919">Privacy</strong>: Manage caller ID blocking, screening, etc.</p>
</li>
<li data-start="2964" data-end="3031">
<p data-start="2966" data-end="3031"><strong data-start="2966" data-end="2992">CID &amp; Internal Options</strong>: Internal/external caller ID handling.</p>
</li>
</ul>
<hr data-start="3033" data-end="3036">
<h3 data-start="3038" data-end="3080">✅ Creating an Extension (Step-by-Step)</h3>
<ol data-start="3082" data-end="3462">
<li data-start="3082" data-end="3121">
<p data-start="3085" data-end="3121">Go to <strong data-start="3091" data-end="3120">Applications → Extensions</strong>.</p>
</li>
<li data-start="3122" data-end="3149">
<p data-start="3125" data-end="3149">Click <strong data-start="3131" data-end="3148">Add Extension</strong>.</p>
</li>
<li data-start="3150" data-end="3221">
<p data-start="3153" data-end="3221">Choose <strong data-start="3160" data-end="3187">Add New PJSIP Extension</strong> (or Chan_SIP if you're using it).</p>
</li>
<li data-start="3222" data-end="3330">
<p data-start="3225" data-end="3233">Fill in:</p>
<ul data-start="3237" data-end="3330">
<li data-start="3237" data-end="3267">
<p data-start="3239" data-end="3267"><code data-start="3239" data-end="3255">User Extension</code>: e.g., 1001</p>
</li>
<li data-start="3271" data-end="3297">
<p data-start="3273" data-end="3297"><code data-start="3273" data-end="3287">Display Name</code>: John Doe</p>
</li>
<li data-start="3301" data-end="3330">
<p data-start="3303" data-end="3330"><code data-start="3303" data-end="3311">Secret</code>: A secure password</p>
</li>
</ul>
</li>
<li data-start="3331" data-end="3380">
<p data-start="3334" data-end="3380">Optional: configure voicemail, follow-me, etc.</p>
</li>
<li data-start="3381" data-end="3401">
<p data-start="3384" data-end="3401">Click <strong data-start="3390" data-end="3400">Submit</strong>.</p>
</li>
<li data-start="3402" data-end="3462">
<p data-start="3405" data-end="3462">Click <strong data-start="3411" data-end="3427">Apply Config</strong> (top bar) to activate the changes.</p>
</li>
</ol>
<hr data-start="3464" data-end="3467">
<h3 data-start="3469" data-end="3489">🔒 Security Tips</h3>
<ul data-start="3491" data-end="3673">
<li data-start="3491" data-end="3520">
<p data-start="3493" data-end="3520">Use <strong data-start="3497" data-end="3519">strong SIP secrets</strong>.</p>
</li>
<li data-start="3521" data-end="3559">
<p data-start="3523" data-end="3559">Limit allowed codecs and transports.</p>
</li>
<li data-start="3560" data-end="3604">
<p data-start="3562" data-end="3604">Use <strong data-start="3566" data-end="3578">fail2ban</strong> and <strong data-start="3583" data-end="3595">firewall</strong> modules.</p>
</li>
<li data-start="3605" data-end="3673">
<p data-start="3607" data-end="3673">Avoid exposing ports like 5060 to the internet without protection.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>


![image](https://github.com/user-attachments/assets/561dad63-53dc-44bd-afbc-9ee44933ff60)