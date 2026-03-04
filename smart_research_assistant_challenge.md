# Senior Full Stack Coding Challenge

## Build a Smart Research Assistant

### Overview

Teams often need to quickly explore unfamiliar topics, technologies, or
problem spaces. Your task is to build a **small application that helps
users research a topic and produce a structured summary.**

The goal is not perfection --- it's to demonstrate **how you design,
prototype, and make engineering decisions.**

------------------------------------------------------------------------

# The Problem

Build a small web application where a user can enter a research question
and receive:

-   a generated summary
-   key takeaways
-   relevant sources
-   structured output

### Example

**Input**

    What are the tradeoffs between GraphQL and REST APIs?

**Output Example**

Summary\
GraphQL provides flexible querying while REST offers simpler caching and
infrastructure...

Key Takeaways

-   GraphQL reduces overfetching
-   REST benefits from mature ecosystem
-   GraphQL adds complexity to caching

Sources

-   https://example.com

Structured Output (JSON)

``` json
{
  "summary": "...",
  "takeaways": [],
  "sources": []
}
```

------------------------------------------------------------------------

# Requirements

## 1. Frontend

Create a simple interface where users can:

-   Enter a research question
-   Submit the request
-   View the results

Results should display:

-   summary
-   bullet takeaways
-   sources

Simple but clean UI is sufficient.

------------------------------------------------------------------------

## 2. Backend

Implement an API that:

-   Accepts the research query
-   Generates the structured result
-   Returns JSON

You may:

-   integrate an LLM
-   call external APIs
-   mock certain functionality

Your approach matters more than completeness.

------------------------------------------------------------------------

## 3. Structured Output

Your backend should return structured data similar to:

``` json
{
  "query": "GraphQL vs REST",
  "summary": "...",
  "takeaways": [
    "...",
    "..."
  ],
  "sources": [
    "https://example.com"
  ]
}
```

------------------------------------------------------------------------

## 4. Architecture

Design the application with reasonable structure.

Example:

    frontend/
    backend/
    services/

We are interested in **how you organize the system**.

------------------------------------------------------------------------

## 5. Error Handling

Your system should gracefully handle cases like:

-   empty queries
-   API failures
-   malformed responses

------------------------------------------------------------------------

# Example Stack (Optional)

Candidates may use any stack, but common choices include:

-   React / Next.js
-   Node.js / Express / FastAPI
-   OpenAI / Claude / local models
-   Docker (optional)

------------------------------------------------------------------------

Anthropic key to use for challenge:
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
