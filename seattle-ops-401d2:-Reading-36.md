Cross-site scripting (XSS) creates an imposter webpage, allowing an attacker to circumvent the same origin policy. Once this attack is in progress, a malicious website executes a JS script the can access anything the user can. The three main types of XSS attacks are:

Reflected XSS, where the malicious script comes from the current HTTP request.
Stored XSS, where the malicious script comes from the website's database.
DOM-based XSS, where the vulnerability exists in client-side code rather than server-side code. 

You can detect these vulnerabilities using Burp Suite's web scanner as well as test them out yourself. So key ways to defend against a XSS attack is by filtering inputs on arrival, encode data on output, use appropriate response headers and and employ content Security Policy.