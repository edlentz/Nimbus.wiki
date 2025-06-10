Inbound routes is the programming for the inbound calls over the trunks you have.  ANY trunk will be filtered to the inbound routes to ascertain where inside the system the call should be routed to.

![image](https://github.com/user-attachments/assets/1b0625f6-8ade-4c47-9b45-3cb054f872aa)

![image](https://github.com/user-attachments/assets/51133ee8-2c19-4876-a1cb-e16c8da19c90)

The above screenshot shows how an inbound route is programmed.  There is a gotcha here.  Notice the field CallerID Number?  The entry is Any?  If you put a phone number in that field the ONLY call that will be processed is a call from that CallerID Number!  So if you want to restrict a call to that DID number from a specific number you can use this.  Otherwise leave the entry here as ANY.

 How to Use CallerID Number for Area Code Filtering
You can use wildcards or pattern matching to filter based on area codes. The format generally depends on how your trunk delivers the Caller ID (with or without a leading 1 or +1, etc.). Here's how you might match based on a U.S. area code like 212.

Example: Match calls from area code 212
If CallerID is in 10-digit format:

Copy
Edit
212XXXXXXX
If CallerID is in 11-digit format (with leading 1):

Copy
Edit
1212XXXXXXX
If CallerID uses a pattern, you can also try using Asterisk pattern matching syntax:

sql
Copy
Edit
_212XXXXXXX       ; Matches 10-digit numbers starting with 212
_1212XXXXXXX      ; Matches 11-digit numbers starting with 1-212
You can enter multiple routes to cover each pattern, or use a more general pattern if your trunks are consistent.

🟡 Important Notes
Consistency: Your trunk's CallerID format must be consistent. SIP trunks may deliver numbers as:

10-digit (e.g., 2125551234)
11-digit with leading 1 (e.g., 12125551234)
E.164 format (e.g., +12125551234)

Pattern Matching Tips:
_ starts a pattern.
X matches any digit 0–9.
. matches one or more characters.
So _1212XXXXXXX matches all 11-digit numbers starting with 1212.
Caller ID Name is separate — this filter is only for the number.
