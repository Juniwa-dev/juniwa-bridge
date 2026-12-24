# Brancher Bridge à votre assistant IA

[English below](#connect-bridge-to-your-ai-assistant)

**Adresse à donner à votre assistant :** `https://mon.juniwa.fr/mcp`

## Avant de commencer

1. [Créez votre compte gratuit](https://mon.juniwa.fr/espace-client?lang=fr#inscription).
2. Installez Bridge sur votre ordinateur et reliez-le à votre compte avec le code affiché dans « Mes PC ».
3. Choisissez les dossiers que votre IA peut lire. Laissez l'ordinateur allumé pendant l'utilisation.

## Selon votre assistant

| Assistant | Où ajouter l'adresse |
|---|---|
| Claude | Page des connecteurs, « + Add », puis « Add custom connector » |
| ChatGPT | [Page Plugins](https://chatgpt.com/plugins), bouton « + », puis « Add custom MCP server » (selon votre offre et les réglages de votre espace) |
| Mistral (Le Chat, Vibe) | Page « Connectors », « + Add Connector », onglet « Custom MCP Connector » |
| Cursor | Fichier `mcp.json`, voir ci-dessous |
| Antigravity | Fichier `mcp_config.json`, voir ci-dessous |

Une page JUNIWA s'ouvre ensuite : connectez-vous, vérifiez le nom de l'assistant, puis autorisez l'accès.

Cursor :

```json
{ "mcpServers": { "juniwa-bridge": { "url": "https://mon.juniwa.fr/mcp" } } }
```

Antigravity :

```json
{ "mcpServers": { "juniwa-bridge": { "serverUrl": "https://mon.juniwa.fr/mcp" } } }
```

## Premier essai

Trois exemples, avec le nom d'un dossier que vous avez autorisé :

1. « Liste les fichiers de mon dossier Projets. »
2. « Cherche le mot facture dans mon dossier Projets et dis-moi quels fichiers le contiennent. »
3. « Lis notes-reunion.txt et résume les décisions. »

Si l'assistant répond que le PC est hors ligne, vérifiez que l'ordinateur est allumé et que Bridge est lancé. Besoin d'aide : [support@juniwa.fr](mailto:support@juniwa.fr).

---

# Connect Bridge to your AI assistant

**Address to give your assistant:** `https://mon.juniwa.fr/mcp`

## Before you start

1. [Create your free account](https://mon.juniwa.fr/espace-client?lang=en#inscription).
2. Install Bridge on your computer and link it to your account with the code shown in your client area.
3. Choose the folders your AI may read. Keep the computer on while you use it.

## By assistant

| Assistant | Where to add the address |
|---|---|
| Claude | Connectors page, “+ Add”, then “Add custom connector” |
| ChatGPT | [Plugins page](https://chatgpt.com/plugins), “+” button, then “Add custom MCP server” (depends on your plan and workspace settings) |
| Mistral (Le Chat, Vibe) | Connectors page, “+ Add Connector”, “Custom MCP Connector” tab |
| Cursor | `mcp.json` file, same content as above |
| Antigravity | `mcp_config.json` file, same content as above |

A JUNIWA page then opens: sign in, check the assistant's name, and allow access.

## First try

Three examples, using the name of a folder you allowed:

1. “List the files in my Projects folder.”
2. “Search my Projects folder for the word invoice and tell me which files contain it.”
3. “Read meeting-notes.txt and summarise the decisions.”

With a free account, the assistant can read, list and search. It cannot change your files. If it says the PC is offline, check that the computer is on and Bridge is running. Help: [support@juniwa.fr](mailto:support@juniwa.fr) · [Privacy](https://mon.juniwa.fr/confidentialite) · [Terms](https://mon.juniwa.fr/cgv)
