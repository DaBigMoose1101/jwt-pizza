# Peer Penetration Test

**Porter Nichols**
**Colby Parise**

---

## Colby Parise — Peer Attacks

### Attack 1

Used Burp Suite to attempt to change the cost of pizza. This was hardened and I was unable to change the price to 0.00001 BTC.

- **Severity:** 3 (unsuccessful)
- **Date:** 12/7/2026 3:55PM
- **Classification:** Business logic manipulation

![Attack 1 – price tampering attempt](images/colby-attack-1-price.png)

### Attack 2

Used Burp Suite to get some basic configuration data. It gives the frontend build version (20261203.232917), and the headers show that Amazon S3 serves the file through CloudFront.

- **Severity:** 1
- **Date:** 12/7/2026 4:05PM
- **Classification:** Information disclosure

![Attack 2 – configuration data disclosure](images/colby-attack-2-config.png)

### Attack 3

Attempted to go to admin dashboard with diner role.

- **Severity:** 3 (unsuccessful)
- **Date:** 4:20PM
- **Classification:** Broken access control

![Attack 3 – admin dashboard with diner role](images/colby-attack-3-admin-dashboard.png)

### Attack 4

Attempted to change role. Was unsuccessful, it must have been hardened.

- **Severity:** 3 (unsuccessful)
- **Date:** 12/7/2026 4:35PM
- **Classification:** Broken access control

![Attack 4 – role change attempt](images/colby-attack-4-role.png)

### Attack 5

Attempted to change the order token. Was unsuccessful.

- **Severity:** 3 (unsuccessful)
- **Date:** 12/7/2026 4:40PM
- **Classification:** Token tampering

![Attack 5 – order token tampering](images/colby-attack-5-order-token.png)

---

## Colby Parise — Self Attack

### 1. Express configuration disclosure

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Information Disclosure |
| Severity       | 1 |
| Description    | A diagnostic response exposes Node.js/Express configuration details that could help an attacker plan further attacks. |
| Images         | *Not included in the PDF (referenced as `Express-exposure.png`)* |
| Corrections    | Disable public diagnostics and remove sensitive configuration values from responses. |

### 2. Unauthorized account access

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Broken Authentication |
| Severity       | 3 |
| Description    | An unauthenticated test client can access an account without valid credentials. |
| Images         | *Not included in the PDF (referenced as `unauthorized_user.png`)* |
| Corrections    | Enforce server-side authentication and authorization on every protected route. |

### 3. Pizza price tampering

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Business Logic Manipulation |
| Severity       | 3 |
| Description    | A checkout accepts a client-supplied pizza price instead of using the trusted server-side menu price. |
| Images         | *Not included in the PDF (referenced as `Changed-pizza-price.png`)* |
| Corrections    | Calculate prices on the server from trusted menu data and validate order contents. |

### 4. Unauthorized administrator access

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | Locally hosted JWT Pizza API |
| Classification | Broken Access Control |
| Severity       | 3 |
| Description    | A standard test account can reach an administrator-only action. |
| Images         | *Not included in the PDF (referenced as `unauthorized_user.png`)* |
| Corrections    | Check roles and permissions on the server for every administrative action. |

### 5. Altered order token rejected

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | December 7, 2026 |
| Target         | pizza-factory.cs329.click/api/order/verify |
| Classification | Token Tampering Attempt — Blocked |
| Severity       | N/A — no vulnerability demonstrated |
| Description    | The original order token returned HTTP 200 with "valid". Changing one signature character returned HTTP 403 with "invalid". The tampering attempt was blocked. |
| Images         | *Not included in the PDF (referenced as `Changed-order-token.png`)* |
| Corrections    | None indicated by this test; retain signature validation. |

---

## Porter Nichols — Peer Attacks

### Attack 1

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | pizza-service.colbypizza.click |
| Classification | Identification and Authentication Failures |
| Severity       | 2 |
| Description    | Attempted to login as admin on the service URL with a blank password field. Received a valid auth token and 200 response code. |
| Corrections    | Check password validity in the backend. |

![Attack 1 – admin login with blank password](images/porter-attack-1-blank-password.png)

### Attack 2

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | pizza.colbypizza.click |
| Classification | Identification and Authentication Failures |
| Severity       | 2 |
| Description    | Attempted to login as admin using default "admin" password. Attack was successful. I had full administrative access to the site. |
| Corrections    | Change admin password or privileges. |

![Attack 2 – admin login with default password](images/porter-attack-2-default-admin.png)

### Attack 3

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | pizza-service.colbypizza.click |
| Classification | Injection |
| Severity       | 0 |
| Description    | Attempted to get access with a SQL injection attack. Received 404 meaning payloads were properly parameterized. |
| Corrections    | None |

![Attack 3 – SQL injection attempt](images/porter-attack-3-sql-injection.png)

### Attack 4

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | pizza-service.colbypizza.click |
| Classification | Mishandled Exceptions |
| Severity       | 3 |
| Description    | Error logs dumped into HTTP responses. This means attackers can perform SQL injection attacks and get information from the database they are not supposed to have. |
| Corrections    | Fix responses to not have errors sent back to the client, and sanitize SQL queries before running them. |

![Attack 4 – error logs in HTTP responses](images/porter-attack-4-error-logs.png)

### Attack 5

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | pizza-service.colbypizza.click |
| Classification | Insecure Design |
| Severity       | 0 |
| Description    | Attempted to pass admin role as part of the payload to see if the backend trusted the client to handle role assignment during registration. Backend successfully stopped the attack. |
| Corrections    | No correction needed. |

![Attack 5 – admin role in registration payload](images/porter-attack-5-role-registration.png)

---

## Porter Nichols — Self Attacks

### Self Attack 1

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | Locally Hosted JWT Pizza Service |
| Classification | Identification and Authentication Failures |
| Severity       | 2 |
| Description    | Attempted to login as admin on the service URL with a blank password field. Received a valid auth token and 200 response code. |
| Corrections    | Check password validity in the backend. |

![Self Attack 1 – admin login with blank password](images/porter-attack-1-blank-password.png)

### Self Attack 2

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | Locally Hosted JWT Pizza Service |
| Classification | Identification and Authentication Failures |
| Severity       | 2 |
| Description    | Attempted to login as admin using default "admin" password. Attack was successful. I had full administrative access to the site. |
| Image          | Forgot to take one… |
| Corrections    | Change admin password or privileges. |

### Self Attack 3

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | Locally Hosted JWT Pizza Service |
| Classification | Injection |
| Severity       | 0 |
| Description    | Attempted to get access with a SQL injection attack. Received 404 meaning payloads were properly parameterized. |
| Corrections    | None |

![Self Attack 3 – SQL injection attempt](images/porter-attack-3-sql-injection.png)

### Self Attack 4

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | Locally Hosted JWT Pizza Service |
| Classification | Mishandled Exceptions |
| Severity       | 3 |
| Description    | Error logs dumped into HTTP responses. This means attackers can perform SQL injection attacks and get information from the database they are not supposed to have. |
| Corrections    | Fix responses to not have errors sent back to the client, and sanitize SQL queries before running them. |

![Self Attack 4 – error logs in HTTP responses](images/porter-attack-4-error-logs.png)

### Self Attack 5

| **Item**       | **Result** |
| :------------- | :--------- |
| Date           | 12/07/2026 |
| Target         | Locally Hosted JWT Pizza Service |
| Classification | Insecure Design |
| Severity       | 0 |
| Description    | Attempted to pass admin role as part of the payload to see if the backend trusted the client to handle role assignment during registration. Backend successfully stopped the attack. |
| Corrections    | No correction needed. |

![Self Attack 5 – admin role in registration payload](images/porter-attack-5-role-registration.png)

---

## Combined Summary of Learnings

These tests showed how one missed check on the server can undermine the security of the whole site. Strengthening a site starts with removing default credentials, requiring valid passwords, and checking permissions on every protected action. The server should also calculate prices from trusted data, use parameterized queries, and keep detailed errors in private logs. Retesting after each fix helps confirm that the server blocks the original attempt while normal users can still use the site. Further improvement can be made in cryptography. Neither of us encrypted crucial information that was stored inside of our database or while in transit.

This deliverable also showed us different tools that are available for penetration testing and hardening an app against attack. Burp is an excellent resource to use when searching for exploits. Using AI to do preliminary checks on the code base gave us a starting point to look for different vulnerabilities, confirm their existence, and correct them. Most of the vulnerabilities were found in the backend or service side of the app. This is because the original developers put most of the safeguards for user input inside of the application's client or frontend code.
