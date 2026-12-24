# I-MVC

**Status · 24 December 2026.** Architecture proposal for public review. A first prototype is available and the comparison is planned.

A user approves a renewal reminder for 11 May. Their departure date changes, so the same operation with the same arguments would now schedule it for 9 May. What did the user agree to? Would the web app and the assistant make the same decision?

**I-MVC (Intent-driven Model–View–Controller)** is a technology-independent reference architecture for applications people, agents and automations use together. People can ask for an outcome or choose an operation directly. Both paths use the application's shared capability contracts, business rules and execution checks.

The application establishes what an action would do, checks what the user approved and reports which effects it can confirm. Different interfaces can present the same choice using forms, cards or text. If an interface cannot communicate a required choice faithfully, it can hand off to a suitable interface or stop before execution.

## Start here

1. [Renewal example](examples/renewal.md) walks through a direct read, an approved write and a change after approval.
2. [Architecture v0.3.1](specs/architecture/v0.3.1.md) defines the Core principles, architectural boundaries and initial conformance scenarios. Its [review and assessment guidance (§4.7)](specs/architecture/v0.3.1.md#47-adversarial-review-and-assessment-guidance) shows how to assess the renewal cases.
3. [Conventional baseline](docs/conventional-baseline.md) describes the shared-services design the prototype will be compared against.
4. [I-MVC prototype](https://github.com/Bershik/i-mvc-prototype) implements the first slice of the renewal scenario.

## What the experiment will test

Conventional application services with preview and commit have a plausible path to satisfying Core. The planned comparison asks whether making the responsibilities explicit helps a team preserve the same approval and outcome across interfaces, and how much work it takes to add an interface or change an approval rule. The companion design method will be assessed separately by tracing a policy change through operations, decisions, presentations and tests.

## Public review

**What is the simplest design you would ship to preserve the user’s approval across a web app and an assistant when the reminder date changes?**

Share a concrete alternative, a counterexample or a clause that would be hard to assess. If you have an example, describe what the user saw, what they approved, what changed and what the app would do next.

## Licence

The I-MVC documentation in this repository is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). [Licence text](LICENSE) · [Creative Commons deed](https://creativecommons.org/licenses/by/4.0/).
