# 🛡️ Broken Access Control Assessment (User Deletion)

This repository contains the results of a security assessment focused on the **Broken Access Control** (specifically, missing authorization) vulnerability in the OWASP Juice Shop application.

## 🎯 Target Information

*   **Target URL:** `http://localhost:3000`
*   **Application:** OWASP Juice Shop
*   **Vulnerable Endpoint Tested:** `DELETE /api/Users/{id}`
*   **Tools Used:** [OWASP ZAP](https://www.zaproxy.org/) (Interception) & [Postman](https://www.postman.com/) (Request Replay)

## 🛠️ The Test

The objective was to determine if the API allows deleting a user without a valid JSON Web Token (JWT). We tested two scenarios using Postman after intercepting a legitimate request with ZAP.

### Scenario 1: With a Valid JWT Token
```http
DELETE /api/Users/27 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <JWT_TOKEN>
