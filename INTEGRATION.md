# ACORN SCAN — Integration / Intégration

## Free partner widget / Widget partenaire gratuit

Download the autonomous FR/EN HTML widgets and instructions from the official [distribution kit](https://acornglobal.ai/_cdn/static/47fc1f2a-a85b-4949-a06f-8bab0b41a393-ACORN-GRAVITY-DISTRIBUTION.zip).

SHA-256 of the ZIP: `e619181e6466500be814a530d9c525fa6754e7067e14d0b64130ef2102fdfe71`.

Unzip the archive and verify its included MANIFEST.sha256 before use. Host the selected HTML file on a dedicated origin you control. The widget checks five preliminary HTML elements locally; no remote scan, no account and no payment. Do not paste private HTML. Detection is heuristic, not a certification.

Téléchargez le ZIP, vérifiez les empreintes du fichier MANIFEST.sha256 et hébergez le fichier HTML de la langue choisie sur une origine dédiée sous votre contrôle. Les cinq contrôles sont exécutés localement. N'insérez pas de données privées. Il ne s'agit ni d'un audit réseau ni d'une certification.

Example / Exemple (adjust height and file path to your site):

```html
<iframe src="/acorn-scan-fr.html" title="ACORN SCAN" width="100%"
 height="650" loading="lazy"
 sandbox="allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox"
 style="border:0;max-width:760px"></iframe>
```

Keep the site's existing security policy intact. Use a dedicated page if inline scripts or styles are restricted. Actual partner hosting has not yet been validated.

## MCP discovery

Public Streamable HTTP endpoint: https://acornglobal.ai/_api/mcp

The [published manifest](server.github.json) is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.carllaliberte%2Facorn-global/versions/1.7.0) as `io.github.carllaliberte/acorn-global`, version 1.7.0. The published record was independently retrieved with HTTP 200 and active status. The earlier domain-namespace candidate is not registered.

Le [manifeste publié](server.github.json) est inscrit au registre officiel, version 1.7.0. Un client MCP compatible avec Streamable HTTP peut utiliser directement l'URL ci-dessus, sans clé ACORN. La présence au registre ne constitue ni certification ni recommandation. Aucun accès administratif ou moyen de paiement n'est fourni par le connecteur.

### Example requests / Exemples de requêtes

- Find an existing AI or website service for my project; show the public price and scope.
- Compare available digital kits and identify the relevant official purchase page.
- Trouver un outil gratuit pour évaluer mon projet Web ou IA.

The connector discovers public offers; it does not execute a purchase, collect card data or guarantee delivery. Verify any commercial terms on the official website before proceeding.

[Documentation](https://acornglobal.ai/dev) · [Free tools / Outils gratuits](https://acornglobal.ai/free-check) · [ACORN GLOBAL](https://acornglobal.ai)
