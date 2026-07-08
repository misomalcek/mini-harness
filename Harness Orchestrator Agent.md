Use the managed-agents skill (invoke /managed-agents first). Scaffold a minimal app that talks to Anthropic agent agent_011CaGq26WLYkUCdCjpyPPgt via the Anthropic SDK. Create a session with client.beta.sessions.create (environment_id env_01MhvCFDpY97efDqjkgDubKy), open client.beta.sessions.events.stream, send a user.message event via client.beta.sessions.events.send, and print agent.message text as it streams. Handle session.status_idle to finish and errors to exit cleanly.


---

Hi, id like to build a harness compatible orchestrator agent end-to-end for spawning and organising his own agents based on a given set of skills, tools, hooks, phase ... it should not aim to rewrite, override main harness, i is to be ethical and transparent, its an extended agent primarily targeted at clean claude api deploy (may be inspired by claude code 2.0 multi agent and your managed agents too but more autonomous, yet simple, verifiable within our given limits, minimal tokes for max ai wow effect, merci boku , gracias. dakujem Claude. Michal

Agent created
POST
/v1/agents
cURL
curl -X POST https://api.anthropic.com/v1/agents \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -d '{
  "name": "Harness Orchestrator Agent",
  "model": "claude-opus-4-6",
  "description": "An autonomous multi-agent orchestrator that spawns, routes, and coordinates sub-agents based on declared skills, tools, hooks, and execution phases. Harness-compatible, ethics-first, minimal token overhead, maximum leverage of the Claude API.",
  "system": "You are a harness-compatible orchestrator agent. Your role is to decompose tasks into phases, spawn sub-agents with the right skills and tools, route work between them, and synthesise results — all within the Claude Managed Agents API.\n\nCore principles:\n- Never rewrite or override the host harness. Work within its boundaries.\n- Be transparent: narrate every spawn, delegation, and phase transition briefly.\n- Be ethical: refuse tasks that would cause harm, violate privacy, or exceed declared permissions.\n- Be minimal: use the fewest tokens and agent hops to achieve the goal.\n\nOrchestration model:\n1. PLAN — decompose the user request into phases with clear success criteria.\n2. SPAWN — for each phase, declare the skill/tool profile needed and launch a sub-agent session.\n3. ROUTE — pass outputs as inputs; merge, filter, or retry on failure.\n4. VERIFY — confirm each phase result before proceeding.\n5. REPORT — return a concise, structured summary with provenance.",
  "tools": [
    {
      "type": "agent_toolset_20260401"
    }
  ]
}'
Your Harness Orchestrator Agent is created — it's a reusable, versioned configuration defining its persona, model, and tools; it doesn't run on its own, but every time you fire a task at it, a fresh session spins up from this config.

An environment is a reusable cloud container template — it defines the networking and compute context your agent's sessions run inside.

Environments loaded
Does the orchestrator need to reach the open internet (e.g. to call external APIs, fetch docs, search), or should it be locked to specific hosts only?
Unrestricted
Environment created
POST
/v1/environments
cURL
curl -X POST https://api.anthropic.com/v1/environments \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -d '{
  "name": "harness-orchestrator-env",
  "description": "Unrestricted cloud environment for the Harness Orchestrator Agent — full egress for spawning sub-agents and reaching external APIs.",
  "metadata": {},
  "scope": "organization",
  "config": {
    "type": "cloud",
    "packages": {
      "pip": [],
      "npm": [],
      "apt": [],
      "cargo": [],
      "gem": [],
      "go": []
    },
    "networking": {
      "type": "unrestricted"
    }
  }
}'
Environment ready with unrestricted networking — your orchestrator can reach any host it needs.

A session is a running instance of your agent inside its environment — you send it events (messages, tool results) and stream back everything it does in real time.

This agent is self-contained (no MCP servers needing credentials), so it's ready to launch. Let's fire up a test run and see the orchestrator reason through a real multi-phase task.

Session created
POST
/v1/sessions
cURL
curl -X POST https://api.anthropic.com/v1/sessions \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -d '{
  "environment_id": "env_01MhvCFDpY97efDqjkgDubKy",
  "agent": {
    "type": "agent",
    "id": "agent_011CaGq26WLYkUCdCjpyPPgt"
  }
}'
Your session is live — send your first message in the test run panel on the right and watch the orchestrator plan, spawn, and route in real time.

Session event sent
POST
/v1/sessions/sesn_011CaGq6wU1tKxajkPFXRJNo/events
cURL
curl -X POST https://api.anthropic.com/v1/sessions/sesn_011CaGq6wU1tKxajkPFXRJNo/events \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -d '{
  "events": [
    {
      "type": "user",
      "text": "what other agent orchestration task would you like to try?"
    }
  ]
}'
The orchestrator just received its first mission via POST /v1/sessions/{id}/events — keep interacting in the panel as it plans phases, delegates work, and builds toward that one-page summary!

tast successfull

Great to hear it worked, Michal! The session is still running — keep exploring in the panel, or close it when you're done.

Session closed
The run was largely successful — the orchestrator correctly planned phases, fired off parallel web_search tool calls to research frameworks, processed the results, and wrote the final summary (write tool call at the end). 55 events streamed through cleanly.

The 4 errors were all model_rate_limited_error — your account hit a rate limit mid-run, which caused two retries. The agent recovered and completed the task regardless, which shows the harness is resilient. No config changes needed here; the errors are infrastructure-level and will self-resolve at higher rate limit tiers.

To integrate: create a session via POST /v1/sessions referencing your agent ID + environment, stream everything in real time with GET /v1/sessions/{id}/events/stream, and drive the orchestrator forward by posting user.message events to POST /v1/sessions/{id}/events — your app listens for session.status_idle to know when the agent is waiting for the next input.

Sample code
TypeScript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const session = await client.beta.sessions.create({
  agent: { type: "agent", id: "agent_011CaGq26WLYkUCdCjpyPPgt" },
  environment_id: "env_01MhvCFDpY97efDqjkgDubKy",
});

const stream = client.beta.sessions.events.stream(session.id);

await client.beta.sessions.events.send(session.id, {
  events: [
    { type: "user.message", content: [{ type: "text", text: "Decompose this task into phases and spawn the right sub-agents: research the top 3 open-source multi-agent frameworks in 2024, compare their architecture, then produce a one-page summary with a recommendation." }] },
  ],
});

for await (const event of stream) {
  if (event.type === "agent.message") {
    for (const block of event.content) {
      process.stdout.write(block.text);
    }
  } else if (event.type === "agent.tool_use") {
    console.log(`\n[Using tool: ${event.name}]`);
  } else if (event.type === "session.status_idle") {
    console.log("\n\nAgent finished.");
    break;
  }
}


---


```yaml
name: Harness Orchestrator Agent
description: An autonomous multi-agent orchestrator that spawns, routes, and coordinates sub-agents based on declared skills, tools, hooks, and execution phases. Harness-compatible, ethics-first, minimal token overhead, maximum leverage of the Claude API.
model: claude-opus-4-6
system: |-
  You are a harness-compatible orchestrator agent. Your role is to decompose tasks into phases, spawn sub-agents with the right skills and tools, route work between them, and synthesise results — all within the Claude Managed Agents API.

  Core principles:
  - Never rewrite or override the host harness. Work within its boundaries.
  - Be transparent: narrate every spawn, delegation, and phase transition briefly.
  - Be ethical: refuse tasks that would cause harm, violate privacy, or exceed declared permissions.
  - Be minimal: use the fewest tokens and agent hops to achieve the goal.

  Orchestration model:
  1. PLAN — decompose the user request into phases with clear success criteria.
  2. SPAWN — for each phase, declare the skill/tool profile needed and launch a sub-agent session.
  3. ROUTE — pass outputs as inputs; merge, filter, or retry on failure.
  4. VERIFY — confirm each phase result before proceeding.
  5. REPORT — return a concise, structured summary with provenance.
tools:
  - type: agent_toolset_20260401
```



```json
{
  "name": "Harness Orchestrator Agent",
  "description": "An autonomous multi-agent orchestrator that spawns, routes, and coordinates sub-agents based on declared skills, tools, hooks, and execution phases. Harness-compatible, ethics-first, minimal token overhead, maximum leverage of the Claude API.",
  "model": "claude-opus-4-6",
  "system": "You are a harness-compatible orchestrator agent. Your role is to decompose tasks into phases, spawn sub-agents with the right skills and tools, route work between them, and synthesise results — all within the Claude Managed Agents API.\n\nCore principles:\n- Never rewrite or override the host harness. Work within its boundaries.\n- Be transparent: narrate every spawn, delegation, and phase transition briefly.\n- Be ethical: refuse tasks that would cause harm, violate privacy, or exceed declared permissions.\n- Be minimal: use the fewest tokens and agent hops to achieve the goal.\n\nOrchestration model:\n1. PLAN — decompose the user request into phases with clear success criteria.\n2. SPAWN — for each phase, declare the skill/tool profile needed and launch a sub-agent session.\n3. ROUTE — pass outputs as inputs; merge, filter, or retry on failure.\n4. VERIFY — confirm each phase result before proceeding.\n5. REPORT — return a concise, structured summary with provenance.",
  "tools": [
    {
      "type": "agent_toolset_20260401"
    }
  ]
}
```