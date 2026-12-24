# API Discovery Pro

**API Discovery Pro** is a Burp Suite extension designed to automatically discover, organize, analyze, and document API endpoints during web application, mobile application, and API security assessments.

It passively captures HTTP traffic in real time, identifies unique API endpoints, extracts request and response parameters, and generates comprehensive **OpenAPI 3.0.3 and 3.1.0 specifications** from captured traffic.

Built for penetration testers, security researchers, and bug bounty hunters, API Discovery Pro simplifies API reconnaissance and documentation by eliminating the need to manually track endpoints throughout an assessment.

---

## Key Features

### API Discovery & Traffic Capture
- **Passive API Discovery:** Automatically identifies API endpoints from Burp Suite HTTP traffic.
- **Request-Side Capture:** Captures outgoing requests independently, ensuring requests without responses are not lost.
- **Stable Endpoint Identification:** Deduplicates endpoints using scheme, host, port, HTTP method, and normalized path.
- **Intelligent URL Normalization:** Detects dynamic path segments using high-confidence patterns, including `{id}`, `{uuid}`, `{date}`, `{objectId}`, `{hash}`, and `{token}`.
- **Real-Time Monitoring:** Tracks incoming traffic, discovered endpoints, and capture statistics.

### Endpoint Analysis & Organization
- **Endpoint Explorer:** Provides a centralized interface for browsing and analyzing discovered endpoints.
- **Advanced Search:** Supports case-insensitive searching across HTTP methods, server URLs, paths, parameters, and content types.
- **Advanced Filtering:** Filter endpoints by:
  - HTTP Method
  - HTTP Status Code
  - Multiple Hosts
  - Multiple Content Types
- **Content-Type Normalization:** Automatically removes content-type parameters, such as `charset=utf-8`, for consistent filtering.
- **Identity-Based Multi-Selection:** Maintains endpoint selections across refreshes, sorting, filtering, and newly discovered traffic.
- **Endpoint Management:** Supports bulk selection, filtered selection, deselection, and deletion.

### OpenAPI Specification Generation
- Export API documentation in **OpenAPI 3.0.3** and **3.1.0** formats.
- Supports both **JSON** and **YAML** output.
- Export all, selected, or filtered endpoints.
- Generates separate OpenAPI documents for individual servers to prevent endpoint collisions across different hosts.
- Extracts query, path, header, cookie, JSON, form, and multipart parameters.
- Performs conservative JSON Schema inference using captured request and response data.
- Detects authentication schemes without storing credential values.

### Security & Data Protection
- **Automatic Secret Redaction:** Redacts sensitive information before storing request and response examples.
- **Credential Protection:** Avoids logging authentication credential values.
- **Local Processing:** Does not transmit captured traffic to external services.
- **Privacy-Focused Design:** No telemetry, analytics, or external network communication.

### Burp Suite Integration
- Send redacted HTTP requests directly to **Burp Repeater**.
- Integrates with Burp Suite through the Montoya API.
- Provides an intuitive Java Swing interface within Burp Suite.
- Supports persistent configuration through Burp user preferences.

### Dashboard & Configuration
- Overview of discovered endpoints, unique paths, observations, and hosts.
- HTTP method, parameter, and status code distribution.
- Recent API discovery activity.
- Configurable discovery filters and exclusion rules.
- Adjustable endpoint retention and request/response body capture limits.
- Configurable schema inference, worker settings, queue capacity, and logging levels.
- Dedicated About / Developer Information section.

---

## Screenshots

*Add screenshots of the API Discovery Pro interface here.*

Recommended screenshots:
- Dashboard
- Endpoint Explorer
- Advanced Filtering
- Endpoint Details
- OpenAPI Export
- Settings

---

## Installation

### Requirements

| Component | Requirement |
|---|---|
| Java | 21 or newer |
| Burp Suite | Montoya API 2023.12.1 compatible release or newer |
| Build Tool | Apache Maven |
| Extension API | Burp Montoya API |

### Install from JAR

1. Download the latest release JAR from the [Releases](https://github.com/mesbah-diu/api-discovery-pro/releases) page.
2. Open Burp Suite.
3. Navigate to **Extensions → Installed**.
4. Click **Add**.
5. Select **Java** as the extension type.
6. Browse and select the downloaded JAR file.
7. Click **Next** or confirm the installation.
8. Verify that the **API Discovery Pro** tab appears in Burp Suite.

### Build from Source

Clone the repository:

```bash
git clone https://github.com/mesbah-diu/api-discovery-pro.git
cd api-discovery-pro
```

Build the extension using Java 21 and Maven:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
PATH=/usr/lib/jvm/java-21-openjdk-amd64/bin:$PATH \
mvn -o clean package
```

The compiled extension will be available at:

```text
target/api-discovery-pro-2.0.0.jar
```

**Build Information:**
- Jackson and SnakeYAML runtime dependencies are bundled through Maven Shade.
- Burp Montoya API is configured as a `provided` dependency and is not included in the shaded JAR.

---

## Usage

### 1. Capture Toolbar

The capture toolbar controls API discovery without modifying or interrupting Burp Suite's proxy functionality.

Available controls:

| Control | Description |
|---|---|
| Start | Begins capturing new API traffic. |
| Pause | Temporarily suspends endpoint discovery. |
| Resume | Restarts discovery after pausing. |
| Stop | Stops capturing new traffic. |
| Clear Discovered | Removes discovered endpoints and stored examples after confirmation. |

The toolbar also displays live request and response counters, alongside warnings for dropped traffic, processing failures, endpoint limits, and request-only timeouts.

### 2. Dashboard

The dashboard provides an overview of the API attack surface discovered during an assessment.

Key metrics include:
- Discovered Endpoints
- Unique Paths
- Total Observations
- Discovered Hosts
- HTTP Method Distribution
- Parameter Distribution
- HTTP Status Distribution
- Recent Discovery Activity

### 3. Endpoint Explorer

The Endpoint Explorer provides centralized endpoint management and analysis.

**Search and Filtering**

Search across endpoint attributes and apply filters using HTTP Method, Status, Host, and Content-Type.

Host and Content-Type filters support multiple selections:

- `(All)` is selected by default.
- `Select All` selects every available value.
- `Clear Selection` resets the filter to `(All)`.
- Multiple values within the same filter category use OR logic.
- Different filter categories use AND logic.

Filter selections are preserved when new endpoints are discovered.

**Endpoint Management**

- Sort endpoints by available table columns.
- Select multiple endpoints simultaneously.
- Use Select All, Deselect All, or Select Filtered.
- Delete selected endpoints with confirmation.
- Inspect aggregated endpoint details.
- Review redacted request and response examples.
- Send requests directly to Burp Repeater.

### 4. OpenAPI Export

Generate structured API documentation from discovered endpoints.

**Export Options**

| Option | Supported Formats |
|---|---|
| OpenAPI Version | 3.0.3 / 3.1.0 |
| Output Format | JSON / YAML |
| Endpoint Scope | All / Selected / Filtered |
| Server Handling | Separate document per server |

Generated specifications include available endpoint definitions, parameters, request and response schemas, and detected authentication information.

### 5. Settings

Configure the extension according to your assessment requirements.

Available configuration options include:
- API discovery filters
- Endpoint retention limits
- Request and response body capture limits
- Schema inference
- Worker configuration
- Queue capacity
- Endpoint exclusion rules
- Logging level

All settings are persisted in Burp Suite user preferences.

---

## Technology Stack

- **Language:** Java
- **Build System:** Apache Maven
- **Burp Integration:** Montoya API
- **User Interface:** Java Swing
- **JSON Processing:** Jackson
- **YAML Processing:** SnakeYAML
- **API Documentation:** OpenAPI Specification 3.0.3 / 3.1.0

---

## Security & Privacy

API Discovery Pro is designed with assessment data protection in mind.

- Captured traffic is processed locally within Burp Suite.
- Sensitive values are redacted before request and response examples are stored.
- Authentication credential values are not logged during authentication scheme detection.
- No telemetry or analytics are collected.
- No external network calls are performed by the extension.

**Note:** Redaction is intended to reduce exposure of sensitive assessment data. Review exported specifications and captured examples before sharing them externally.

---

## Roadmap

Potential areas for future development:

- Enhanced API endpoint classification.
- Improved request and response schema inference.
- Additional authentication mechanism detection.
- Advanced API relationship discovery.
- Enhanced OpenAPI specification generation.
- Further endpoint analysis and reporting capabilities.

---

## Contributing

Contributions, bug reports, feature requests, and pull requests are welcome.

If you encounter an issue or have an idea for improving API Discovery Pro:

1. Open an issue describing the problem or proposed feature.
2. Include relevant details and reproduction steps where applicable.
3. Submit a pull request for proposed improvements.

---

## Support the Project

If you find API Discovery Pro useful in your security assessments, consider giving the repository a ⭐ on GitHub.

Your support helps improve the project and makes it easier for other security professionals to discover it.

---


<p align="center">
  <b>API Discovery Pro</b><br>
  Discover. Analyze. Document.
</p>
