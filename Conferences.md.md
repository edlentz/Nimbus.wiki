<html>
<body>
<!--StartFragment--><p data-start="45" data-end="251">In <strong data-start="48" data-end="59">FreePBX</strong>, the <strong data-start="65" data-end="87">Conferences module</strong> allows you to create <strong data-start="109" data-end="134">virtual meeting rooms</strong> where multiple callers (internal or external) can dial in and talk to each other — like a <strong data-start="225" data-end="250">teleconference bridge</strong>.</p>
<blockquote data-start="253" data-end="370">
<p data-start="255" data-end="370">It’s a way to allow multiple people to join a single call, useful for meetings, support teams, remote workers, etc.</p>
</blockquote>
<hr data-start="372" data-end="375">
<h3 data-start="377" data-end="397">🔧 Core Features</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Feature | Description
-- | --
Conference Room Number | An internal extension that users dial to join the meeting.
PINs | Security codes for participants and/or admins.
Music on Hold | Played until the conference starts.
User/Leader Roles | Define who controls the room (mute others, kick users, etc.).
Announce Join/Leave | Audio notification when users join or leave.
Talker Optimization | Mutes non-talking users to save bandwidth and improve quality.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<p data-start="2151" data-end="2191">Click <strong data-start="2157" data-end="2167">Submit</strong>, then <strong data-start="2174" data-end="2190">Apply Config</strong>.</p>
<hr data-start="2193" data-end="2196">
<h3 data-start="2198" data-end="2232">☎️ Dialing into the Conference</h3>
<ul data-start="2234" data-end="2404">
<li data-start="2234" data-end="2320">
<p data-start="2236" data-end="2320"><strong data-start="2236" data-end="2254">Internal Users</strong>: Dial the <strong data-start="2265" data-end="2286">conference number</strong> (e.g., <code data-start="2294" data-end="2300">8000</code>) from their phones.</p>
</li>
<li data-start="2321" data-end="2404">
<p data-start="2323" data-end="2404"><strong data-start="2323" data-end="2343">External Callers</strong>: Route a <strong data-start="2353" data-end="2360">DID</strong> to the conference (via <strong data-start="2384" data-end="2402">Inbound Routes</strong>).</p>
</li>
</ul>
<p data-start="2406" data-end="2414">Example:</p>
<ol data-start="2416" data-end="2533">
<li data-start="2416" data-end="2465">
<p data-start="2419" data-end="2465">Create an Inbound Route for DID <code data-start="2451" data-end="2465">123-456-7890</code></p>
</li>
<li data-start="2466" data-end="2533">
<p data-start="2469" data-end="2533">Set Destination to → <strong data-start="2490" data-end="2533">Conferences → 8000 (Sales Meeting Room)</strong></p>
</li>
</ol>
<p data-start="2535" data-end="2592">Now external callers can dial in from outside the office.</p><!--EndFragment-->
</body>
</html>