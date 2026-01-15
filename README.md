# Day-19-100-Days-challenge-in-cybersecurity-
## 📅 Day 19: SQL Injection (SQLi) & Input Validation

**Topic:** Web Application Vulnerabilities  
**Focus:** Understanding how improper input validation leads to database exposure.

### 📝 Summary
On Day 19, I explored how SQL Injection attacks leverage the lack of sanitization in user inputs. If an application concatenates user input directly into a SQL query string without validation, it becomes vulnerable to manipulation.

### 💥 The Vulnerability
When input validation is "improper," the application accepts special characters (like `'`, `--`, `;`) that have specific meanings in SQL.

**Vulnerable Code Example (Do NOT use):**
```javascript
// This concatenates the input directly, allowing injection
const query = "SELECT * FROM users WHERE name = '" + userInput + "'";
