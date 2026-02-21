# Nginx Anti-DoS Protection System

This project helps your website stay alive even when many people (or robots) try to crash it at the same time.

---

## 1. What is DoS?
**DoS** stands for **Denial of Service**. 
Imagine you have a small shop. Suddenly, 1,000 people come by just to stand in front of your door. They don't buy anything, but they make it impossible for real customers to enter.
On the internet, a DoS attack is when a bad person sends too many messages to a server so it becomes very slow or "dies" (crashes).

## 2. Testing Tools: A Double-Edged Sword
Tools like **Apache JMeter**, **LoadRunner**, and **Locust** are made for good things. Engineers use them to test if a server is strong (Performance Test).
However, in the hands of bad people, these tools become a "knife." They use them to send millions of requests and make a server go down. This is the "ugly side" of testing tools.

## 3. High-End Protection
Big companies use expensive "Shields" to protect their servers. Three famous brands are:
1.  **F5 Big-IP**
2.  **Citrix**
3.  **Fortinet**

These are powerful but can be very expensive for small projects.

## 4. Our Solution: Nginx + Fail2Ban + Iptables
We created a "smart shield" using free tools that work together:

### How it works:
1.  **Nginx Proxy (The Gatekeeper)**: It limits how many requests one person can make (Rate Limiting). If someone is too fast, Nginx says "Wait!" (Error 429).
2.  **Fail2Ban (The Detective)**: It reads the Nginx error logs. If it sees the same IP getting "Wait!" (Error 429) more than 100 times in 5 minutes, it calls the police.
3.  **Iptables Whitelist (The Safe List)**: We only allow "Safe Users" (like Cloudflare and the Owner) to talk to the server. Everyone else is blocked at the front fence (Kernel level).

**Effectiveness**: This setup is **very strong** because the blocking happens at the "Kernel Level." The server doesn't even have to "answer" the bad guy; it just drops their messages like trash.

---

## 5. System Architecture
Below is the map of how our system works:

![Architecture](design/arsitekur.jpg)

**How it works (Step-by-Step):**
1.  **Incoming Traffic**: Requests from the internet hit the "Front Fence" (our server).
2.  **Smart Whitelist**: The system is smart. It knows if you are a "Good Friend" (Owner/Cloudflare) even if you are behind a **NAT** (many people using 1 IP) or using a **Public IP**.
3.  **The Gatekeeper (Nginx)**: Nginx checks every request. If someone is too fast, Nginx records a "429 Too Many Requests" error.
4.  **The Detective (Fail2Ban)**: Fail2Ban watches the records. If it sees the "429 pattern" from the same person too many times, it locks the door.
5.  **Safe Delivery**: Only "Clean Traffic" is allowed to go to the **Backend ABC**, which stays safe behind the proxy.

---

## 6. Project Screenshots
Here is how the system looks when it is running:

### Step 1: Starting the System
We use Docker to start all parts of the shield easily.
![Docker Deploy](ss/0-docker-deploy.png)

### Step 2: The Shield is Working
Nginx is now monitoring everything.
![Nginx Working](ss/1-ngnix-anti-dos-working.png)

### Step 3: Whitelist & Security
We make sure the Owner (IP 192.168.100.35) can always get in, even behind a NAT.
![Firewall Whitelist](ss/2-nginx-proxy-firewall-whitelist-ip.png)

### Step 4: Catching the Bad Guy
Fail2Ban is now searching the Nginx logs to match the **"Error 429" pattern**. It finds the IP of the attacker perfectly.
![Fail2Ban Pattern](ss/3-1-fail2ban-matching-paternt-read-nginx-error.png)

### Step 5: Banning the IP
The bad IP is now "Banned" in the system firewall and cannot enter anymore.
![Banned IP](ss/3-2-fail2ban-banned.png)
![Ban Time](ss/3-3-fail2ban-banned-with-time-ban.png)

### Step 6: Backend is Safe Behind Proxy
Even during an attack, our real app (**Backend ABC**) stays happy because it sits safely behind the Nginx Proxy.
![Backend App](ss/4-1-app-backend-abc-lewat-proxy.png)
![Backend Direct](ss/4-2-app-backend-abc.png)

### Step 7: Testing the Attack
We used a script to simulate a real DoS attack to prove the shield works.
![DoS Test 1](ss/5-1-test-dos.png)
![DoS Test 2](ss/5-2-test-dos-2.png)
![DoS Test 3](ss/5-3-test-dos-3.png)
![DoS Test 4](ss/5-4-test-dos-3-3.png)
![DoS Test 5](ss/5-5-test-dos.png)

### Step 8: Low CPU Usage
Because we block bad guys at the "Fence," the server CPU stays low and safe.
![Server Utilization](ss/6-utilization-server-anti-dos.png)


