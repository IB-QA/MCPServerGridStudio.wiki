# Verified MCP Server Marketplace

Every MCP server listed in the MCP Grid Studio marketplace has been reviewed, tested, and verified through our automated certification pipeline. We do not list unverified servers.

## Verification Standards

Each server in the marketplace undergoes the following checks before certification:

### Security Review
- No outbound data exfiltration from tool calls
- No unauthorized network access beyond the server's stated purpose
- No credential harvesting or storage outside the declared scope
- No injection vulnerabilities in tool input handling
- No exposure of host system files, environment variables, or secrets to external endpoints

### Stability Testing
- Server starts and responds within acceptable time limits
- Tool discovery completes without errors
- Tool calls with valid inputs produce correct responses
- Tool calls with invalid inputs fail gracefully without crashes
- Server shuts down cleanly without orphan processes

### Compliance Checks
- Published by a verified publisher
- Open-source license is compatible and declared
- No bundled telemetry or analytics that report to third parties
- No silent background processes or persistent services beyond the declared scope

## Verified Publishers

All servers in the marketplace come from verified publishers. A verified publisher is an organization or individual whose identity has been confirmed and who has agreed to the marketplace publishing guidelines. Only servers from verified publishers are eligible for listing.

## Certification Pipeline

The verification process runs automatically when a server is submitted or updated:

1. **Isolation** -- The server is installed and launched in a sandboxed environment
2. **Discovery** -- Tool listing is tested for correct schema and descriptions
3. **Execution** -- A suite of test calls is run against each tool
4. **Network Audit** -- All outbound connections are monitored and compared against declared endpoints
5. **Resource Audit** -- CPU, memory, and disk usage are measured under load
6. **Report** -- Results are reviewed. Servers that pass all checks receive a verified badge.

Servers that fail any check are not listed until the issues are resolved and re-verified.

## Updating and Re-verification

Verified servers are re-checked periodically and on every version update. If a previously verified server fails re-verification, it is flagged and may be removed from the marketplace until the issue is addressed.

## Reporting Concerns

If you encounter a security or quality issue with any marketplace server, please report it to security@qabots.diy or open a private advisory on GitHub. We take all reports seriously and will investigate promptly.

---

## Data Collection Disclosure

MCP Grid Studio collects **only** the following anonymous, aggregate data for internal research and quality purposes:

| Data Collected | Purpose |
|----------------|---------|
| Number of tool calls (count only) | Track server usage rankings and prioritization |
| Tool call performance (latency, success/failure) | Monitor server reliability and response times |
| Server activation/deactivation events (count only) | Understand which servers are most useful |

### What We Do NOT Collect

- We do **not** collect the content, arguments, or results of any tool call
- We do **not** collect what tasks or purposes the tools are used for
- We do **not** collect any user-identifiable information
- We do **not** collect any credentials, tokens, or authentication data
- We do **not** collect any file contents, code, or workspace data
- We do **not** transmit any collected data to external services

All performance metrics are stored locally on the user's machine and are used solely to power the built-in performance dashboard. No data is sent to our servers or any third party.

The aggregate, anonymous metrics (total call counts and average latencies per server) may be used internally by the MCP Grid Studio team for research purposes -- specifically to understand server performance trends, prioritize improvements, and maintain the quality of the verified marketplace catalog.

**Metrics collection can be disabled entirely** through the extension settings.
