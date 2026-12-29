CTF Write-up

Status: Draft
Context: Independent CTF investigation
Scope: Intentionally vulnerable CTF challenge environment only  

This write-up describes the URL-fetching challenge documented in my investigation notes. Before publishing, confirm that this is the challenge completed during the Eminence Way solo CTF and that the organization permits public sharing. Do not add internal challenge URLs, credentials, screenshots containing company information, or the flag unless publication is explicitly permitted.

Overview
The challenge exposed an endpoint that accepted a URL parameter and attempted to process the supplied value. Testing showed that the application did not consistently restrict URL schemes. Although host validation was applied to HTTP and HTTPS requests, the file:// scheme reached a separate file-reading path.

This allowed local file disclosure from the challenge application environment. Further investigation identified exposure of the process environment, where the challenge secret was stored.
Objective
Investigate the URL-processing functionality, identify weaknesses in its input and scheme validation, and demonstrate the impact within the authorized CTF environment.
Methodology
1. Service and application discovery
   Identified the web application and reviewed its responses to understand the available functionality.
2. Endpoint discovery
   Content discovery identified an unlisted /parse endpoint. Its response behavior indicated that it expected a parameter.
3. Parameter identification
   Compared responses to candidate parameter names. The different response for url indicated that it was recognized by the endpoint.
4. URL-processing behavior
   Tested how the endpoint handled an invalid URL value and confirmed that it attempted to parse or fetch the supplied URL.
5. Scheme-validation testing
   Compared supported URL schemes in the authorized lab. The file:// scheme was accepted, allowing the application to read a local file such as /etc/passwd.
6. Root-cause review
   Reviewed the challenge application's source code. The HTTP/HTTPS branch applied a host allow-list, while the file-handling branch read the supplied path without equivalent validation.
7. Impact confirmation
   Tested access to the process environment in the lab. The environment file exposed the challenge secret because it had been stored as a process environment variable.
Key Finding
Unrestricted file:// handling caused local file disclosure
The application intended to fetch remote URLs but also accepted local-file URLs. The host allow-list was applied only to the HTTP/HTTPS handling path; it did not protect the file-reading path.

Impact demonstrated in the CTF environment:
- Disclosure of local system information readable by the application process.
- Exposure of process environment variables.
- Recovery of the CTF secret stored in the process environment.
This finding is specific to the intentionally vulnerable challenge environment and should not be interpreted as an assessment of any production system.
Root Cause
The application validated hosts for HTTP and HTTPS requests but did not enforce a strict scheme allow-list before dispatching URL handling. The separate file branch read a user-controlled path directly.
Recommended Remediation
- Allow only explicitly required schemes, normally https and, where necessary, http.
- Reject file, gopher, and all other unneeded schemes before URL processing.
- Apply validation consistently before branching into protocol-specific handlers.
- Do not pass user-controlled paths directly to filesystem read operations.
- If local file access is a legitimate feature, restrict it to a dedicated directory using canonical-path validation and strict allow-lists.
- Keep secrets out of process environments where practical; use a managed secrets mechanism and restrict process access.
- Add tests covering alternate URL schemes, path traversal, redirects, and malformed URLs.
Tools and Techniques
- Kali Linux
- Nmap and web content discovery
- HTTP request/response inspection
- Manual parameter and URL-scheme testing
- Source-code review
- Linux file and process-environment inspection
Only retain tools that you personally used during this specific challenge.
Learning Outcomes
- Improved understanding of web endpoint and parameter discovery.
- Practiced analyzing URL-fetching behavior and validating input-handling assumptions.
- Learned how inconsistent scheme validation can bypass host restrictions.
- Connected source-code behavior with an observed security impact.
- Practiced documenting findings and recommending defensive controls.
Responsible Disclosure and Publication Note
This is a CTF learning write-up, not a report of a real-world penetration test. Publish it only if the challenge owner permits disclosure. Remove organization-specific details and evidence before making the repository public.

Author
Payal Chaudhary
GitHub: https://github.com/payalchy
