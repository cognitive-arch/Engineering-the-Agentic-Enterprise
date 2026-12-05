# From Business Problem to First Agentic Capability

*Part 6 of 7 | A hands-on blueprint for an enterprise pilot*

The quickest way to lose control of an agentic initiative is to begin with a large “multi-agent platform” before proving one business outcome.

Instead, start with a narrow capability, real business rules, synthetic data where needed, and a repeatable evaluation process.

Let’s build the first version of our B2B Quote-to-Order capability.

## Step 1: Write a one-page pilot charter

The charter should answer five questions: What problem are we solving? Who owns it? What is in scope? What is explicitly out of scope? How will we know it worked?

For our example, the initial scope is **draft quotation preparation**. Autonomous order submission and discount overrides are out of scope. Sales Operations owns the business outcome.

## Step 2: Establish a non-agent baseline

Measure the current quote preparation time and quality. Also test a simpler alternative, such as fixed workflow steps with a single AI request-extraction component.

The agent must earn its complexity by performing better on relevant business measures.

## Step 3: Design the smallest useful flow

**Buyer request → structured requirements → governed catalog search → compatibility validation → ERP pricing and stock checks → policy validation → draft quote → sales review**

The agent interprets ambiguous product requirements and decides which permitted information to retrieve. Domain services provide authoritative data. A workflow engine handles the approved sequence and failure states.

Use a small tool set:

| Tool | Permission | Source of truth |
|---|---|---|
| `search_products` | Read | Catalog/PIM |
| `get_compatibility_evidence` | Read | Product rules or specialist data |
| `get_contract_price` | Read | ERP pricing |
| `check_inventory` | Read | Inventory service |
| `save_draft_quote` | Controlled write | Quote service |

Do not expose broader API permissions than the agent needs. Tool calls must carry the authenticated business context, and services must enforce customer and tenant boundaries.

## Step 4: Define the output contract

A draft quote should have a structured schema that includes customer context, verified product identifiers, quantities, source-backed unit prices, inventory status, and any unresolved issues.

The model may draft an explanation. It must not invent a product ID, an unavailable price, or compatibility evidence.

Before saving, deterministic validators check every required field and all business constraints.

## Step 5: Test the unhappy path

Create synthetic requests for missing products, conflicting requirements, unavailable stock, expired prices, unauthorized discounts, repeated submissions, and tool outages.

If a required price cannot be retrieved, the correct behavior is to stop or escalate, not to guess.

If a request is repeated, the quote service should prevent unwanted duplicates through a documented idempotency strategy.

## Practical artifact: First Agentic Capability Blueprint

| Blueprint field | Example decision |
|---|---|
| Capability | B2B draft quotation |
| Business owner | Sales Operations |
| Scope | Product matching, verified lookup, draft preparation |
| Out of scope | Price overrides, order submission |
| AI reasoning | Interpret requirements, choose search and lookup steps |
| Deterministic authority | Compatibility checks, ERP prices, inventory, draft persistence |
| Human checkpoint | Unverified product match or commercial exception |
| Baseline | Current manual and fixed-workflow performance |
| Evaluation | Valid drafts, errors, tool misuse, time, cost |
| Fallback | Manual quotation process |

## Step 6: Set release gates before coding

For example, require zero successful unauthorized writes in the security test suite, require every stored price to originate from the pricing service, and set explicit acceptance thresholds for valid drafts, latency, and recovery.

Those are **proposed test conditions**, not claims that the system has already met them. The business and engineering teams must agree on the actual thresholds.

**Try it:** Complete the blueprint for a single workflow in your organization. Build that vertical slice before adding memory, specialist agents, or complex orchestration.

*Next in Part 7: What changes when the prototype must survive real production conditions?*
