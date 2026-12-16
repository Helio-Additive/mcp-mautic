---
name: mcp
description: Apply Helio Additive's stateless API adapter rules when creating, changing, or reviewing an MCP server, its tools, or its backing API integration in mcp-* repositories.
---

# Helio MCP servers

Keep the MCP server a thin layer around a backing API. Map tool inputs to API
requests and map API responses to tool results. The backing service owns state,
workflow decisions, and business logic.

- Use [graphql-client](https://github.com/graphql-rust/graphql-client) with `#[derive(GraphQLQuery)]` for every request to the router GraphQL gateway.
- Never use `include_str!` query strings or raw `workflow_query` calls with
  `serde_json::Value` variables.
- Build generated `Variables` structs from typed inputs; never forward caller JSON.
- Handle generated `ResponseData` through typed fields; never index response `Value`s.
- Use enums for statuses and operations; never compare strings such as `== "READY"`.
- Define tool outputs as structs with `#[derive(Serialize, Deserialize, JsonSchema)]`;
  never build them with `json!()`.
- Keep validation on typed fields, including HTTPS, nonempty host, and no-userinfo
  checks for artifact URLs.

- Never implement state management in the MCP server. Do not add its own
  database, cache (including an in-memory cache), session store, conversation
  history, job registry, or workflow progress tracking.
- Keep tool handling limited to input validation and translation, API calls, and
  result/error translation. Do not duplicate the backing service's business rules.
- Forward request-scoped authentication and explicit resource identifiers to the
  backing API. Do not retain caller credentials or caller context between calls.
- If a capability needs persistence, caching, sessions, or business logic, add it
  to the backing service/API first. Then expose that API operation through a tool.
- For long-running work, let the API create and track the job. Return its job ID
  to the caller and accept that explicit ID in later status/result tools. Fetch
  the current status from the API on each call.
- Use only transient request/transport data needed to execute the current call;
  never make later calls depend on remembered MCP process state. Configure a
  stateless transport rather than introducing server-managed sessions.

For example, implement these mappings:

```text
create_job(input)  -> POST /jobs             -> API's job ID and status
get_job(job_id)   -> GET /jobs/{job_id}      -> API's current status
get_result(id)   -> GET /jobs/{id}/result   -> API's result
```

Do not save a job in an MCP-side map or remember a caller's "last job". Require
the caller to pass the ID, and let the backing API authorize access and retrieve
the job. Ensure another MCP process can handle the next call using only its
explicit inputs and the API.
