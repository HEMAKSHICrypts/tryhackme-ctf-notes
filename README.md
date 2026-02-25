# tryhackme-ctf-notes
CTF notes and learning from TryHackMe (Web,Linux,Networking)
# TryHackMe – HTTP in Detail

## Platform
TryHackMe

## Room
HTTP in Detail

## Concepts Learned
- HTTP request structure
- HTTP methods (GET, POST, PUT, DELETE)
- URL parameters vs Body parameters
- How clients communicate with servers

## HTTP Methods Summary
- GET → Fetch data (URL parameters)
- POST → Send data (Body parameters)
- PUT → Update data (Body parameters)
- DELETE → Remove data

## Example Requests
GET /room HTTP/1.1 GET /blog?id=1 HTTP/1.1 POST /login HTTP/1.1 PUT /user/2 HTTP/1.1 DELETE /user/1 HTTP/1.1

## Key Takeaway
Understanding HTTP is essential for web security, API testing, and authentication attacks.

## Key Takeaway
Strong understanding of HTTP is essential for:
- Web application security
- API testing
- Bug bounty hunting
- CTF challenges and real-world attacks

## Why HTTP Matters in Cybersecurity
Understanding HTTP helps attackers and defenders analyze:
- Authentication mechanisms
- Session handling (cookies, tokens)
- Parameter tampering
- API abuse and misconfigurations

## Sample HTTP Request & Response

### Request
GET /login HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0

### Response
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: sessionid=abc123

## ⚠️ HTTP from an Attacker’s Perspective

Attackers abuse HTTP to:
- Steal session cookies (Session Hijacking)
- Perform parameter tampering
- Bypass authentication
- Abuse insecure APIs
- Exploit misconfigured headers

## HTTP Attacks Mapped to Concepts

| HTTP Concept | Real-world Attack |
|-------------|------------------|
| Cookies | Session Hijacking |
| Headers | Header Injection |
| GET parameters | Parameter Tampering |
| POST requests | CSRF |
| Status Codes | Logic Flaws |

## Cloud Computing
Cloud computing is defined as the on-demand availability of computing resources(such as storage and infrastructure),as services over the internet
# 4 Types of cloud computing
Public,Private,hybrid and Multicloud 
