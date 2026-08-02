# AI Booking Chatbot — Multi-Agent Boat Tour Reservations (n8n)

## Overview
A conversational AI booking assistant, embedded as a branded web chat widget, that lets excursion salespeople check real-time boat trip availability and complete bookings entirely through natural language — no forms, no manual calendar checking.

## The Problem
Sales agencies reselling boat tours needed a fast way to check availability and book trips for their clients without calling or emailing the operator and waiting for a manual reply. That back-and-forth slowed down sales and cost bookings during peak demand.

## The Solution
Built a multi-agent AI system in n8n (using LangChain nodes) that:
1. **Runs as a branded, embeddable chat widget** with custom styling matching the client's brand
2. **Orchestrates a main conversational agent** (GPT-based) that manages the conversation, decides when to check availability vs. when to book, and enforces strict conversational rules (e.g. never asking for booking details before confirming availability)
3. **Delegates to specialized sub-agents** — a dedicated `CheckAvailability` agent and a dedicated `createBooking` agent — each with narrowly scoped instructions and their own tool access, rather than one agent trying to do everything
4. **Authenticates and calls the booking platform's API** (OAuth-style token grant → authenticated booking/availability requests) to check live availability and create confirmed reservations
5. **Extracts structured parameters from free-text conversation** (date/time, trip length, guest count, agency name, payment status) using `$fromAI()` parameter extraction, so the agent can call tools with correctly typed, validated data
6. **Enforces business rules in the prompt layer** — timezone conversion to Unix timestamps, product-to-ticket-type mapping, payment status logic — so the LLM never has to "guess" business logic

## Key Technical Challenges Solved
- **Multi-agent architecture** — split responsibilities across a main orchestrator agent and two specialized sub-agents to keep each agent's instructions focused and reliable, rather than overloading one prompt with every rule
- **Reliable structured extraction from conversation** — used `$fromAI()` with explicit parameter descriptions so free-form chat input reliably becomes valid API payloads (Unix timestamps, ticket type IDs, etc.)
- **Timezone-safe date handling** — all agent instructions explicitly define how to convert human-readable dates into Unix timestamps in the correct timezone, avoiding a common source of silent booking errors
- **Tool-call design for LLM consumption** — sub-agent outputs are constrained to strict, minimal formats (e.g. `OK: [date] | [spots]`) so the main agent can parse and act on them reliably, rather than passing loose natural language between agents
- **Session-based memory** — used a buffer window memory keyed to the chat session so the agent maintains context across a multi-turn booking conversation

## Result
- Agencies can check availability and book trips conversationally, in seconds, without waiting on a human
- Consistent, rule-governed behavior (business logic lives in the prompt, not left to LLM improvisation)
- Modular multi-agent design makes it straightforward to add new capabilities (e.g. cancellations, modifications) as separate sub-agents

- ## Architecture: Two-Part System
This project has two workflow files that work together:
- **`workflow.json`** — the AI orchestrator: the LangChain-based agent(s) that manage conversation, decide when to check availability vs. book, and extract structured data from natural language
- **`tools-workflow.json`** — the tool implementations the agent actually calls: webhook endpoints for checking real-time availability (with fallback logic to search the next available day if the requested slot is full), creating confirmed bookings via the TuriTop API, and syncing confirmed bookings to Google Calendar

This separation mirrors how production AI agent systems are typically built — the LLM reasons and orchestrates, while narrowly-scoped, deterministic tools handle the actual API calls and business logic.

## Tech Stack
`n8n` · `LangChain (n8n nodes)` · `OpenAI GPT` · `Multi-agent orchestration` · `REST API integration` · `Session memory` · `Embedded chat widget`

## Workflow File
See [`workflow.json`](./workflow.json) for the exported n8n workflow.

---
*Note: This workflow was built for a real client's booking system. All API credentials (including live authentication secrets embedded in the original export), personal contact details, business domain references, and branding have been fully removed or replaced with placeholders for this public example.*
