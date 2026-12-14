 <h1 align="center">CyberDefenders – RetailBreach</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-CyberDefenders-blue" />
  <img src="https://img.shields.io/badge/Category-Network%20Forensics-purple" />
  <img src="https://img.shields.io/badge/Tool-Wireshark-orange" />
  <img src="https://img.shields.io/badge/Focus-DFIR-red" />
</p>

<p align="center">
  <strong>Network Forensics Investigation of a Simulated Retail Platform Breach</strong>
</p>

<p align="center">
  <a href="https://cyberdefenders.org/blueteam-ctf-challenges/retailbreach/">Official Challenge Reference</a>
</p>

---

## 1. Lab Overview

This investigation examines a simulated security incident involving a retail web application. The objective is to analyze captured network traffic, identify suspicious communication patterns, reconstruct relevant attacker activity, and document the security implications.

The investigation was performed using Wireshark and the supplied PCAP file. The analysis focuses on network reconnaissance, suspicious HTTP requests, web application abuse, session-related activity, and attempts to access sensitive server resources.

### Lab Information

<div align="center">
<table>
  <tr><th align="center">Attribute</th><th align="center">Details</th></tr>
  <tr><td align="center">Platform</td><td align="center">CyberDefenders</td></tr>
  <tr><td align="center">Challenge</td><td align="center">RetailBreach</td></tr>
  <tr><td align="center">Category</td><td align="center">Network Forensics</td></tr>
  <tr><td align="center">Difficulty</td><td align="center">Easy</td></tr>
  <tr><td align="center">Primary Tool</td><td align="center">Wireshark</td></tr>
  <tr><td align="center">Evidence Source</td><td align="center">PCAP</td></tr>
</table>
</div>

## 2. Investigation Objectives

The investigation aimed to:

- Examine the supplied packet capture and understand the network environment.
- Identify unusual communication patterns between participating hosts.
- Investigate HTTP requests associated with reconnaissance activity.
- Examine suspicious web application interactions.
- Reconstruct the relationship between application activity and administrator interactions.
- Investigate suspicious session-related requests.
- Examine requests targeting sensitive server resources.
- Document findings and recommend defensive measures.

## 3. Investigation Environment

### Tools Used

<div align="center">
<table>
  <tr><th align="center">Tool</th><th align="center">Purpose</th></tr>
  <tr><td align="center">Wireshark</td><td align="center">Packet inspection and network traffic analysis</td></tr>
  <tr><td align="center">Display Filters</td><td align="center">Filtering relevant network communications</td></tr>
  <tr><td align="center">HTTP Stream Analysis</td><td align="center">Reconstructing HTTP request and response exchanges</td></tr>
  <tr><td align="center">PCAP Analysis</td><td align="center">Investigating captured network evidence</td></tr>
</table>
</div>

### Evidence File

- **Filename:** `RetailBreach.pcap`
- **Format:** Packet Capture
- **Analysis Environment:** Wireshark

## 4. Initial PCAP Analysis

The investigation began with an examination of the packet capture's general properties, followed by protocol distribution and traffic statistics.

The initial analysis established the scope of the captured communications and helped identify protocols requiring further investigation.

### 4.1 PCAP Properties

The capture was inspected to understand its packet count, duration, size, and encapsulation.

<p align="center">
  <img src="evidence/SS-01-pcap-properties.png" width="850" alt="PCAP properties" />
</p>
<p align="center"><em>Figure 1 – Initial PCAP properties and capture metadata.</em></p>

### 4.2 Protocol Hierarchy

The Protocol Hierarchy view was used to identify the major protocols represented in the capture.

HTTP traffic formed a significant portion of the observed communication, making application-layer investigation a primary focus. SSH traffic was also present in the capture.

<p align="center">
  <img src="evidence/SS-02-protocol-hierarchy.png" width="850" alt="Protocol hierarchy" />
</p>
<p align="center"><em>Figure 2 – Protocol distribution observed in the capture.</em></p>

### 4.3 HTTP Statistics

HTTP statistics were examined to understand the distribution of requests and response status codes.

The observed traffic included successful responses, redirects, access restrictions, and a substantial number of unsuccessful requests. This provided a basis for investigating potential enumeration activity.

<p align="center">
  <img src="evidence/SS-03-http-statistics.png" width="850" alt="HTTP statistics" />
</p>
<p align="center"><em>Figure 3 – HTTP request and response statistics.</em></p>

## 5. Endpoint Analysis

The IPv4 Endpoints view was used to examine the hosts participating in the captured communication.

Traffic volume and communication patterns were considered together to distinguish ordinary application activity from potentially suspicious behavior.

<p align="center">
  <img src="evidence/SS-04-ipv4-endpoints.png" width="850" alt="IPv4 endpoints" />
</p>
<p align="center"><em>Figure 4 – IPv4 endpoint statistics.</em></p>

### 5.1 Administrator Traffic

The administrator-related traffic was isolated and examined to understand the interaction between the administrative host and the web application.

The investigation focused on identifying relevant HTTP requests and correlating them with the suspicious activity observed elsewhere in the capture.

<p align="center">
  <img src="evidence/SS-05-admin-traffic.png" width="850" alt="Administrator traffic" />
</p>
<p align="center"><em>Figure 5 – Inspection of administrator-related network traffic.</em></p>

### 5.2 Suspicious Host Activity

The traffic associated with the suspicious endpoint was examined in greater detail.

Repeated HTTP requests and interactions with application resources indicated behavior consistent with automated reconnaissance. These observations were subsequently correlated with the HTTP request details.

<p align="center">
  <img src="evidence/SS-06-attacker-traffic.png" width="850" alt="Suspicious host traffic" />
</p>
<p align="center"><em>Figure 6 – Suspicious endpoint communication patterns.</em></p>

## 6. Web Reconnaissance Analysis

Further inspection of HTTP requests revealed repeated attempts to discover application directories and resources.

The HTTP request headers and user-agent information were examined to understand the nature of the activity.

The repeated requests to different application paths were consistent with automated directory enumeration.

<p align="center">
  <img src="evidence/SS-07-gobuster-identification.png" width="850" alt="Directory enumeration investigation" />
</p>
<p align="center"><em>Figure 7 – HTTP request analysis identifying automated directory enumeration activity.</em></p>

## 7. Web Application Attack Analysis

### 7.1 Suspicious Review Submission

The HTTP request history was examined for unusual interactions with the application's review functionality.

A suspicious review submission contained script-based content designed to execute in a browser context. The submitted content was associated with an attempt to transmit browser session information to an external host.

This behavior is consistent with a stored Cross-Site Scripting (XSS) attack.

<p align="center">
  <img src="evidence/SS-08-xss-injection.png" width="850" alt="Suspicious review submission" />
</p>
<p align="center"><em>Figure 8 – Inspection of the suspicious review submission.</em></p>

### 7.2 Administrator Interaction

The subsequent administrator-related HTTP traffic was examined to investigate whether the suspicious application content was accessed.

The relevant request timestamps were correlated with the earlier application activity to reconstruct the sequence of events.

The packet-level timestamps were used as the primary reference for the timeline. HTTP Date headers were treated as response metadata rather than exact packet-arrival timestamps.

<p align="center">
  <img src="evidence/SS-09-admin-page-visit.png" width="850" alt="Administrator page visit" />
</p>
<p align="center"><em>Figure 9 – Administrator interaction with the application.</em></p>

## 8. Session-Related Activity

The investigation continued by examining HTTP cookies and session-related information in the captured requests.

The traffic showed activity consistent with the reuse of session information in subsequent communications.

This behavior raised concerns about session confidentiality and the possibility of unauthorized access through session hijacking.

Sensitive session values have intentionally been excluded from this public report.

<p align="center">
  <img src="evidence/SS-10-session-hijacking.png" width="850" alt="Session-related traffic" />
</p>
<p align="center"><em>Figure 10 – Analysis of session-related HTTP communication. Sensitive values are not reproduced.</em></p>

## 9. Directory Traversal Investigation

The final stage of the investigation involved examining requests directed toward an administrative logging functionality.

A suspicious request included path manipulation intended to navigate outside the expected application directory and target a sensitive system file.

This behavior is consistent with a directory traversal attempt.

The captured request establishes that an access attempt occurred. The request alone does not establish that the targeted file was successfully retrieved.

<p align="center">
  <img src="evidence/SS-11-directory-traversal.png" width="850" alt="Directory traversal request" />
</p>
<p align="center"><em>Figure 11 – Inspection of the suspicious administrative file-access request.</em></p>

## 10. Attack Timeline

The following timeline summarizes the sequence reconstructed from the packet capture. It describes the observed stages without publishing challenge-specific answer values.

<div align="center">
<table>
  <tr>
    <th align="center">Stage</th>
    <th align="center">Observed Activity</th>
    <th align="center">Investigation Significance</th>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">Automated web reconnaissance</td>
    <td align="center">Discovery of application resources</td>
  </tr>
  <tr>
    <td align="center">02</td>
    <td align="center">Suspicious review submission</td>
    <td align="center">Potential stored XSS introduction</td>
  </tr>
  <tr>
    <td align="center">03</td>
    <td align="center">Administrator interaction</td>
    <td align="center">Potential execution context for malicious content</td>
  </tr>
  <tr>
    <td align="center">04</td>
    <td align="center">External session-related communication</td>
    <td align="center">Possible session information exposure</td>
  </tr>
  <tr>
    <td align="center">05</td>
    <td align="center">Subsequent session-related requests</td>
    <td align="center">Activity consistent with session reuse</td>
  </tr>
  <tr>
    <td align="center">06</td>
    <td align="center">Administrative file-access request</td>
    <td align="center">Directory traversal attempt</td>
  </tr>
</table>
</div>

## 11. Security Findings

The investigation identified several security concerns in the simulated retail application.

<div align="center">
<table>
  <tr>
    <th align="center">Finding</th>
    <th align="center">Security Impact</th>
  </tr>
  <tr>
    <td align="center">Automated Directory Enumeration</td>
    <td align="center">May expose application resources and administrative paths.</td>
  </tr>
  <tr>
    <td align="center">Stored Cross-Site Scripting</td>
    <td align="center">May enable execution of attacker-controlled scripts in users' browsers.</td>
  </tr>
  <tr>
    <td align="center">Session Information Exposure</td>
    <td align="center">May allow unauthorized use of an authenticated session.</td>
  </tr>
  <tr>
    <td align="center">Directory Traversal Attempt</td>
    <td align="center">May expose sensitive files if application controls are insufficient.</td>
  </tr>
</table>
</div>

## 12. Defensive Recommendations

Based on the observed activity, the following security controls are recommended:

- **Input Validation:** Validate and sanitize user-supplied content before storing or processing it.
- **Output Encoding:** Apply context-aware output encoding to prevent script execution in browser contexts.
- **Content Security Policy:** Implement a restrictive CSP to reduce the impact of injected scripts.
- **Secure Session Management:** Use Secure, HttpOnly, and SameSite cookie attributes.
- **Session Rotation:** Regenerate session identifiers after authentication and privilege changes.
- **Session Revocation:** Invalidate potentially compromised sessions and require re-authentication.
- **Path Validation:** Restrict file access to approved application directories and canonicalize requested paths.
- **Access Control:** Enforce authorization checks for administrative functionality.
- **Monitoring:** Alert on repeated directory enumeration, suspicious HTTP requests, and abnormal session usage.
- **Logging:** Maintain detailed application and authentication logs to support incident investigation.

## 13. Investigation Limitations

This investigation is based on the supplied network packet capture.

- Encrypted application traffic, if present, may limit visibility into application-layer content.
- A suspicious request does not independently prove that the requested operation succeeded.
- The presence of a malicious payload does not by itself establish successful execution.
- Session-related traffic provides evidence of suspicious behavior, but application-side authentication logs would strengthen confirmation.
- No conclusions about server compromise beyond the available packet evidence should be assumed.

## 14. Conclusion

The RetailBreach investigation demonstrates how network traffic analysis can be used to reconstruct a multi-stage web application attack.

By examining protocol statistics, endpoint behavior, HTTP request patterns, request headers, cookies, and administrative interactions, the investigation identified activity consistent with automated reconnaissance, stored XSS, possible session compromise, and a directory traversal attempt.

The exercise highlights the importance of correlating network evidence across multiple stages rather than relying on individual suspicious packets.

Wireshark proved valuable in identifying communication patterns, reconstructing HTTP exchanges, and documenting the observed activity.

## 15. References

- [CyberDefenders – RetailBreach](https://cyberdefenders.org/blueteam-ctf-challenges/retailbreach/)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [OWASP Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)

---

<p align="center">
  <strong>Investigation performed using Wireshark | CyberDefenders DFIR Lab</strong>
</p>