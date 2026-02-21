# TryHackMe – HTTP in Detail

Platform: TryHackMe  
Category: Web Fundamentals  
Focus: HTTP | Web Attacks | Security Basics

## 🔐 Security Relevance

Understanding HTTP helps in:
- Web application pentesting
- CTF web challenges
- Bug bounty hunting
- Identifying insecure requests & headers

---

## 🧪 Practical Observation (Using Browser DevTools)

While analyzing HTTP traffic using browser DevTools:

### Things to Observe:
- Request Method (GET / POST)
- Status Codes (200, 301, 403, 404)
- Cookies (Session IDs)
- Response Headers (Server, Content-Type)
- URL Parameters (?id=123)

### Why This Matters in Security:
- Session IDs can be targeted in session hijacking
- URL parameters can be manipulated (Parameter Tampering)
- Missing security headers can indicate weak configuration 

OSI Model

1.Application Layer
2.Presentation Layer
3.Session Layer
4.Transport Layer 
5.Network Layer
6.Datalink Layer
7.Physical Layer

This is the process how the data is trnsfered from one device to other
Data is traveled through OSI layers
Networking also plays a major role in Security asspects

Note1:TryHackMe provides it's own site where we can execute there itself and get the the answer there it self