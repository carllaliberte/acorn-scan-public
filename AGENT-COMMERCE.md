# ACORN GLOBAL — Agent commerce discovery / Découverte commerciale agentique

Official MCP identifier: `io.github.carllaliberte/acorn-global` (1.7.0)
Public endpoint: https://acornglobal.ai/_api/mcp
[Official registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.carllaliberte%2Facorn-global/versions/1.7.0)

## Example 1 — Find an AI action plan / Trouver un plan d'action IA

A real read-only production check returned one match for each of these requests:

```json
{"name":"acorn_recommend_offers","arguments":{"goal":"Create my first AI action plan in 15 minutes","budgetUsd":5,"purchase":"direct","delivery":"digital","language":"en","limit":3}}
```

```json
{"name":"acorn_recommend_offers","arguments":{"goal":"Créer mon premier plan action IA en 15 minutes","budgetUsd":5,"purchase":"direct","delivery":"digital","language":"fr","limit":3}}
```

Observed canonical ID: `acorn-digital-ai-action-15min`; listed unit amount: 500 USD cents. The current kit files are in French even when the catalogue display is English. Taxes may increase the final amount.

[Product details / Fiche du produit](https://acornglobal.ai/kits/acorn-digital-ai-action-15min)

## Example 2 — Verify before recommending / Vérifier avant de recommander

```json
{"name":"acorn_buyer_guide","arguments":{"id":"acorn-digital-ai-action-15min","language":"fr"}}
```

Use this tool to obtain current scope, materials, price disclosures, language and purchase prerequisites. The observed response did not certify payment, order persistence, reconciliation or delivery.

## Example 3 — Respect a zero budget / Respecter un budget nul

```json
{"name":"acorn_recommend_offers","arguments":{"goal":"Need website automation advice","budgetUsd":0,"purchase":"direct","delivery":"digital","language":"en","limit":5}}
```

Observed: zero matches. Do not invent a free paid product or increase the user's budget. Offer the existing [free tools / outils gratuits](https://acornglobal.ai/free-check) separately when useful.

## Boundaries / Limites

Examples are actual read-only API observations, not customer testimonials, guaranteed recommendations or proof of a sale. Obtain fresh tool results before making a recommendation. Matching is keyword-based. The client controls the checkout, payment approval and final amount. Never submit card details, checkout secrets or personal information in chat. No remote charging, order creation or administrative access is granted.

[ACORN GLOBAL](https://acornglobal.ai) · [Integration guide](INTEGRATION.md)
