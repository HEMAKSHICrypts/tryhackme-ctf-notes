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

### API APPLICATION PROGRAMMIMING INTERFACE
- An API is bridge that allows two software applications to talk to eaach other 
- This APIs can be attacked
- They connect frontend and backend 
- They enable cloud communication
- They reuse service
- Apps dont't need to build everything from scratch

