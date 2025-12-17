# liferay-DXP-nuclei-templates
Collection of Nuclei templates for security testing Liferay DXP Portal instances.

## Templates

| Template | Severity | Description |
|----------|----------|-------------|
| `liferay-fingerprint.yaml` | Info | Fingerprint Liferay instances and extract version information |
| `liferay-api-user-enumeration.yaml` | Medium | User enumeration via REST and JSONWS APIs |
| `liferay-api-documentation-exposure.yaml` | Low | Check for exposed API documentation (Swagger/JSONWS) |
| `liferay-admin-portlets-exposure.yaml` | High | Test unauthorized access to admin portlets |
| `liferay-auth-endpoints.yaml` | Medium | Identify authentication endpoints and misconfigurations |
| `liferay-idor-user-accounts.yaml` | High | Test IDOR vulnerabilities in user accounts endpoints |
| `liferay-search-api-bypass.yaml` | Medium | Bypass restrictions using Search API |
| `liferay-document-enumeration.yaml` | Medium | Enumerate documents and files via APIs |
| `CVE-2024-25604.yaml` | Critical | Privilege escalation vulnerability (Liferay 7.2.0-7.4.x) |

## Quick Start

```bash
# Run all templates
nuclei -t . -u https://target.com

# Run specific severity levels
nuclei -t . -u https://target.com -severity critical,high

# Run with authentication
nuclei -t . -u https://target.com -H "Cookie: JSESSIONID=your_session"

# Scan multiple targets
nuclei -t . -l targets.txt

# Export results
nuclei -t . -u https://target.com -json -o results.json
```

## Recommended Workflow

```bash
# 1. Fingerprint
nuclei -t liferay-fingerprint.yaml -u https://target.com

# 2. Unauthenticated enumeration
nuclei -t liferay-api-user-enumeration.yaml,liferay-search-api-bypass.yaml -u https://target.com

# 3. Check critical vulnerabilities
nuclei -t CVE-2024-25604.yaml,liferay-admin-portlets-exposure.yaml -u https://target.com

# 4. Authenticated tests
nuclei -t liferay-idor-user-accounts.yaml,liferay-document-enumeration.yaml \
  -u https://target.com \
  -H "Cookie: JSESSIONID=your_session"
```

## Configuration

### Custom IDs

Some templates use example IDs. For better coverage, get real IDs from the browser console:

```javascript
Liferay.ThemeDisplay.getCompanyId()
Liferay.ThemeDisplay.getScopeGroupId()
```

Then update the templates accordingly.

### Rate Limiting

```bash
# Add delay between requests
nuclei -t . -u https://target.com -rate-limit 10

# Limit concurrent requests
nuclei -t . -u https://target.com -c 5
