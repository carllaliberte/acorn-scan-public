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

The [candidate manifest](server.json) describes the existing public server, version 1.7.0. A compatible MCP client can connect directly if its client configuration permits remote servers. No administrative authorization or payment capability is granted. The official registry has validated the manifest format; this does not mean the server is listed. Publication remains pending namespace authentication.

Le manifeste candidat décrit le serveur public existant. Un client MCP compatible peut se connecter directement si sa configuration autorise les serveurs distants. Aucun accès administratif ni capacité de paiement n'est accordé. La validation du format ne constitue pas une inscription au registre officiel.

[Documentation](https://acornglobal.ai/dev) · [Free tools / Outils gratuits](https://acornglobal.ai/free-check) · [ACORN GLOBAL](https://acornglobal.ai)
