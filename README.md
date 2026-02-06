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