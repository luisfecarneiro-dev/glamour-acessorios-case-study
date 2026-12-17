![Glamour Acessórios · 07Dev](cover.png)

[Português](README.md) · **English** &nbsp; / &nbsp; [Luís Felipe Carneiro](https://github.com/luisfecarneiro-dev/luisfecarneiro-dev/blob/main/README.en.md) · [07Dev](https://07devpagerp.com.br)

# Does a larger catalog need a new index?

Search p95 reached 13.6 ms at 1,800 items in the local run. The first page had its highest p95 at 1,000 items. I kept the indexes and flagged the variation for a repeat run.

![Two active items grow to three. A full catalog prevents restoring another item.](flow-en.gif)

[View still image](flow-en.png) · Illustration with synthetic data.

I developed a digital catalog with a cart, WhatsApp ordering, and product management through **07Dev**. This case explains how I investigated catalog expansion: verify the counting rule, measure reads at different dataset sizes, and use query plans to decide whether index changes were warranted.

| Project | Details |
| --- | --- |
| **My role** | Full-stack development, catalog rules, capacity analysis, and validation |
| **Project technologies** | Next.js, TypeScript, and PostgreSQL through Supabase |
| **Interview topic** | Concurrent catalog capacity, store isolation, and interpreting p95 |

## First page and search p95 at 1,000, 1,500 and 1,800 products

![First page and search p95 at 1,000, 1,500 and 1,800 products](evidence-en.png)

On 11 Sep 2026, the local PostgreSQL 16 benchmark used RLS and 30 runs per cell. Page p95 was 160.1, 17.5 and 19.9 ms. Search p95 was 9.4, 12.1 and 13.6 ms. Timings exclude HTTP and rendering. This sample cannot establish that volume caused the spike.

[Source and method](docs/en/validation.md)

## How it works

### The final catalog slot

In a three-slot catalog, activating the third item fills the last slot. Restoring another active item goes through the same check. These numbers are illustrative.

```mermaid
flowchart TD
  A["Create"] --> C{"Uses a new slot?"}
  B["Restore"] --> C
  C -->|No| D["Keep count"]
  C -->|Yes| E{"Room in this store?"}
  E -->|Yes| F["Activate item"]
  E -->|No| G["Reject change"]
```

<details>
<summary><strong>Two concurrent activations</strong></summary>

This is a proposed database test. The in-memory example cannot verify concurrent writes. Either request could win.

```mermaid
sequenceDiagram
  participant A as Request A
  participant B as Request B
  participant D as Catalog
  par One remaining slot
    A->>D: Activate A
  and Same store
    B->>D: Activate B
  end
  D-->>A: Possible success
  D-->>B: Capacity reached
  Note over A,D: Exactly one new slot used
```

</details>

<details>
<summary><strong>When to revisit an index</strong></summary>

The original study kept the indexes. Before proposing a change, I would repeat the run and record cache state, data distribution and query plan.

```mermaid
flowchart TD
  A["Measure p50 and p95"] --> B["Repeat under controlled conditions"]
  B --> C{"Persistent cost?"}
  C -->|Yes| D["Compare execution plans"]
  D --> E["Measure reads and write cost"]
  C -->|No| F["Keep index and monitor"]
```

</details>

## Documentation and demo

- [Architecture](docs/en/architecture.md)
- [Technical decisions](docs/en/decisions.md)
- [Validation and interview walkthrough](docs/en/validation.md)

**Local demo.** Run `node --test example/catalog-capacity.test.mjs` with Node.js 24 and zero external dependencies. The example uses synthetic data to illustrate the capacity rule in memory.

---

**Luís Felipe Guimarães Isaías Carneiro** · [07Dev](https://07devpagerp.com.br) · [Authorship and use](NOTICE.md)

More case studies · [NexoLumi CRM](https://github.com/luisfecarneiro-dev/nexolumi-engineering-study-case/blob/main/README.en.md) · [Capivara Lanches](https://github.com/luisfecarneiro-dev/capivara-commerce-engineering-case-study/blob/main/README.en.md) · [Take Burguer & João Gastrobar](https://github.com/luisfecarneiro-dev/take-joao-case-study/blob/main/README.en.md) · [Olhar Sem Barreiras](https://github.com/luisfecarneiro-dev/olhar-sem-barreiras-case-study/blob/main/README.en.md)
