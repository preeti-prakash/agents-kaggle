1. Custom Tools
   What: Tools you build yourself for specific needs

Advantage: Complete control over functionality — you build exactly what your agent needs

Function Tools ✅ (You've used these!)
What: Python functions converted to agent tools
Examples: get_fee_for_payment_method, get_exchange_rate
Advantage: Turn any Python function into an agent tool instantly

Long Running Function Tools
What: Functions for operations that take significant time
Examples: Human-in-the-loop approvals, file processing
Advantage: Agents can start tasks and continue with other work while waiting

Agent Tools ✅ (You've used these!)
What: Other agents used as tools
Examples: AgentTool(agent=calculation_agent)
Advantage: Build specialist agents and reuse them across different systems

MCP Tools
What: Tools from Model Context Protocol servers
Examples: Filesystem access, Google Maps, databases
Advantage: Connect to any MCP-compatible service without custom integration

OpenAPI Tools
What: Tools automatically generated from API specifications
Examples: REST API endpoints become callable tools
Advantage: No manual coding — just provide an API spec and get working tool

2. Built-in Tools
   What: Pre-built tools provided by ADK
   Advantage: No development time — use immediately with zero setup

Gemini Tools ✅ (You've used these!)
What: Tools that leverage Gemini's capabilities
Examples: google_search, BuiltInCodeExecutor
Advantage: Reliable, tested tools that work out of the box

Google Cloud Tools [needs Google Cloud access]
What: Tools for Google Cloud services and enterprise integration
Examples: BigQueryToolset, SpannerToolset, APIHubToolset
Advantage: Enterprise-grade database and API access with built-in security

Third-party Tools
What: Wrappers for existing tool ecosystems
Examples: Hugging Face, Firecrawl, GitHub Tools
Advantage: Reuse existing tool investments — no need to rebuild what already exists
