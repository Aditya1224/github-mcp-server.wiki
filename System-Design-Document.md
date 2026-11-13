<html>
<body>
<!--StartFragment--><h1><span>GitHub Requirements &amp; Traceability MCP Server</span></h1><h2><span>System Design Document</span></h2><p><strong><span>Document Version:</span></strong><span> 1.0</span><br><strong><span>Status:</span></strong><span> Initial Design</span><br><strong><span>Language:</span></strong><span> Java 21</span><br><strong><span>Framework:</span></strong><span> Spring Boot</span><br><strong><span>AI Runtime:</span></strong><span> Ollama (local LLM)</span><br><strong><span>Integration:</span></strong><span> GitHub REST API</span><br><strong><span>Protocol:</span></strong><span> Model Context Protocol (MCP)</span></p><div><hr></div><h1><span>1. Project Overview</span></h1><h2><span>1.1 Purpose</span></h2><p><span>Build an MCP server that connects GitHub project documentation with requirements engineering.</span></p><p><span>The server will read business and technical documentation from a GitHub Wiki, use an LLM to help generate structured user stories, and create GitHub Issues after explicit human approval.</span></p><p><span>The goal is to reduce manual effort in converting system design documents into implementable development tasks while maintaining traceability between requirements, user stories, and code changes.</span></p><h2><span>1.2 Business Problem</span></h2><p><span>Currently, software development teams often perform these activities manually:</span></p><ol start="1"><li><p><span>Write business requirements.</span></p></li><li><p><span>Document functional and non-functional requirements.</span></p></li><li><p><span>Create system architecture and technical design documents.</span></p></li><li><p><span>Read documentation and manually identify user stories.</span></p></li><li><p><span>Create GitHub Issues.</span></p></li><li><p><span>Connect issues with pull requests and commits.</span></p></li><li><p><span>Verify whether implemented changes satisfy the original requirements.</span></p></li></ol><p><span>This process can result in duplicated work, missing requirements, inconsistent stories, and poor traceability.</span></p><h2><span>1.3 Proposed Solution</span></h2><p><span>Build a Java-based MCP server that provides controlled access to GitHub documentation and issue-management capabilities.</span></p><p><span>The LLM will interpret documentation and propose user stories. The Java application will handle GitHub authentication, API calls, validation, authorization, and audit logging.</span></p><div><hr></div><h1><span>2. Project Scope</span></h1><h2><span>2.1 In Scope</span></h2><ul><li><p><span>Connect to GitHub using secure authentication.</span></p></li><li><p><span>List accessible GitHub repositories.</span></p></li><li><p><span>Read GitHub Wiki pages.</span></p></li><li><p><span>Retrieve documentation content.</span></p></li><li><p><span>Extract functional and non-functional requirements.</span></p></li><li><p><span>Generate user stories using an LLM.</span></p></li><li><p><span>Generate acceptance criteria.</span></p></li><li><p><span>Identify dependencies and potential duplicate stories.</span></p></li><li><p><span>Allow users to review and approve generated stories.</span></p></li><li><p><span>Create GitHub Issues after approval.</span></p></li><li><p><span>Maintain requirement-to-story traceability.</span></p></li><li><p><span>Maintain audit logs without credentials or secrets.</span></p></li><li><p><span>Provide MCP tools for these capabilities.</span></p></li></ul><h2><span>2.2 Out of Scope – Initial Release</span></h2><ul><li><p><span>Automatically merging pull requests.</span></p></li><li><p><span>Automatically committing source code.</span></p></li><li><p><span>Automatically deploying applications.</span></p></li><li><p><span>Autonomous issue creation without human approval.</span></p></li><li><p><span>Direct modification of Wiki documentation.</span></p></li><li><p><span>Access to private repositories without authorized GitHub permissions.</span></p></li></ul><div><hr></div><h1>

## 3.1 Architecture Diagram

```mermaid
flowchart TB
    U["Developer / User"]
    H["MCP Host"]
    L["Local LLM - Ollama"]
    M["Java MCP Server"]
    A["Authentication and Authorization"]
    G["GitHub API Integration"]
    V["Validation and Approval Service"]
    D["Audit and Traceability Store"]
    GH["GitHub"]
    W["GitHub Wiki"]
    I["GitHub Issues"]
    P["GitHub Pull Requests and Commits"]

    U --> H
    H <--> L
    H <--> M
    M --> A
    M --> V
    M --> G
    M --> D
    G <--> GH
    GH --> W
    GH --> I
    GH --> P
    V --> G
```
## 3.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Host as MCP Host
    participant MCP as Java MCP Server
    participant GH as GitHub API
    participant AI as Ollama

    User->>Host: Request user stories
    Host->>MCP: List repositories
    MCP->>GH: Fetch repositories
    GH-->>MCP: Repository list
    MCP-->>Host: Repository list

    Host->>MCP: Read Wiki page
    MCP->>GH: Fetch documentation
    GH-->>MCP: Wiki content
    MCP-->>Host: Documentation

    Host->>AI: Analyze requirements
    AI-->>Host: Generate user stories
    Host-->>User: Display proposed stories

    User->>Host: Approve story
    Host->>MCP: Create approved issue
    MCP->>MCP: Validate approval
    MCP->>GH: Create GitHub Issue
    GH-->>MCP: Issue URL
    MCP-->>Host: Creation result
    Host-->>User: Display issue URL
```

## 3.3 Security Flow Diagram

```mermaid
flowchart TB
    S["Secure Secret Storage"]
    J["Java Authentication Layer"]
    M["Java MCP Server"]
    G["GitHub REST API"]
    L["Ollama LLM"]

    S -->|"Credential"| J
    J -->|"Authenticated request"| G
    M --> J
    M <-->|"Requirements and sanitized content only"| L
    G -->|"API response"| M

    X["Credentials NEVER reach LLM"]
    X -.-> L
```

## 3.4 Component Responsibilities
Component | Responsibility
-- | --
MCP Host | Connects the user, LLM, and MCP server
Ollama | Understands requirements and generates user stories
Java MCP Server | Exposes controlled MCP tools
Authentication Service | Handles GitHub credentials securely
GitHub API Integration | Communicates with GitHub REST APIs
Validation Service | Validates generated stories and approval
Audit Service | Records important operations without secrets
Traceability Service | Maintains requirement-to-issue relationships

<div><hr></div><h1><span>12. Initial Acceptance Criteria</span></h1><p><span>The initial system will be considered successful when:</span></p><ol start="1"><li><p><span>The MCP server starts successfully.</span></p></li><li><p><span>The server connects to an authorized GitHub account.</span></p></li><li><p><span>The server lists authorized repositories.</span></p></li><li><p><span>The server reads selected Wiki documentation.</span></p></li><li><p><span>The server can retrieve existing issues.</span></p></li><li><p><span>Ollama can generate structured user stories from documentation.</span></p></li><li><p><span>Generated stories include acceptance criteria.</span></p></li><li><p><span>The user can review and approve proposed stories.</span></p></li><li><p><span>The server creates issues only after approval.</span></p></li><li><p><span>GitHub credentials are never exposed to Ollama.</span></p></li><li><p><span>Logs and tool responses contain no secrets.</span></p></li><li><p><span>Automated tests verify read and write permissions.</span></p></li></ol><div><hr></div><h1><span>13. Future Enhancements</span></h1><ul><li><p><span>Link GitHub Issues to requirements.</span></p></li><li><p><span>Link pull requests to user stories.</span></p></li><li><p><span>Link commits to GitHub Issues.</span></p></li><li><p><span>Detect requirements without implementation.</span></p></li><li><p><span>Detect code changes without associated requirements.</span></p></li><li><p><span>Generate requirement coverage reports.</span></p></li><li><p><span>Support multiple LLM providers.</span></p></li><li><p><span>Add human approval policies and role-based access.</span></p></li><li><p><span>Add a traceability dashboard.</span></p></li></ul><div><hr></div><h1><span>14. Key Architectural Decision</span></h1><p><span>The LLM is responsible for understanding documentation and proposing structured content.</span></p><p><span>The Java MCP server is responsible for authentication, authorization, validation, business rules, GitHub API operations, and audit logging.</span></p><p><span>The LLM must never independently obtain credentials or bypass the Java server's security controls.</span></p><p><strong><span>This separation is mandatory for the entire project.</span></strong></p><!--EndFragment-->
</body>
</html>