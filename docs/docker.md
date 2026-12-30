# Bridge Free with Docker Desktop

[Français](#français) · [Bridge Free on JUNIWA](https://www.juniwa.fr/en/bridge) · [MCP Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers/fr.juniwa%2Fbridge-free/versions/0.1.0)

## English

**Before you start.** Use Docker Desktop with MCP Toolkit enabled. Bridge Free must be running on the Windows PC you want to use, paired with your Free account in [Mon JUNIWA](https://mon.juniwa.fr/espace-client/bridge). Allow one folder with a sample file. If Windows SmartScreen blocks the Bridge installer, stop and [contact support](mailto:support@juniwa.fr).

1. Run the PowerShell commands below once to download the versioned catalog, add it to Docker Desktop, and create the **JUNIWA Bridge Free** profile.
2. Run the last command, open the URL it prints, and sign in with your Free account. Select the paired PC and approve access. The browser returns to Docker through a temporary local callback.
3. In **Docker Desktop → MCP Toolkit → Profiles**, connect your MCP client to **JUNIWA Bridge Free** if needed. Ask it to read the sample file. A file outside the allowed folder should be refused.

## Français

**Avant de commencer.** Active MCP Toolkit dans Docker Desktop. Bridge Free doit tourner sur le PC Windows à utiliser et être appairé à ton compte Free dans [Mon JUNIWA](https://mon.juniwa.fr/espace-client/bridge). Autorise un dossier avec un fichier de test. Si Windows SmartScreen bloque l’installeur Bridge, arrête-toi à l’alerte et [contacte l’assistance](mailto:support@juniwa.fr).

1. Exécute une fois les commandes PowerShell ci-dessous pour télécharger le catalogue versionné, l’ajouter à Docker Desktop et créer le profil **JUNIWA Bridge Free**.
2. Exécute la dernière commande, ouvre l’adresse qu’elle affiche et connecte-toi avec ton compte Free. Sélectionne le PC appairé et autorise l’accès. Le navigateur revient à Docker par un rappel local temporaire.
3. Dans **Docker Desktop → MCP Toolkit → Profiles**, relie au besoin ton client MCP au profil **JUNIWA Bridge Free**. Demande-lui de lire le fichier de test. Une lecture hors du dossier autorisé doit être refusée.

## PowerShell

```powershell
$catalogDirectory = Join-Path $env:USERPROFILE '.docker\mcp\catalogs'
New-Item -ItemType Directory -Path $catalogDirectory -Force | Out-Null
$catalogFile = Join-Path $catalogDirectory 'juniwa-bridge-free.yaml'
Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/Juniwa-dev/juniwa-bridge/9d75480c4c96968be4660efa277542918664a6d2/docs/docker/juniwa-bridge-free.yaml' -OutFile $catalogFile

docker mcp catalog create juniwa/bridge-free:0.1.0 --title "JUNIWA Bridge Free" --server file://juniwa-bridge-free.yaml
docker mcp profile create --name "JUNIWA Bridge Free" --id juniwa-bridge-free --server catalog://juniwa/bridge-free:0.1.0/fr-juniwa-bridge-free
docker mcp oauth authorize fr-juniwa-bridge-free
```

[Download the catalog / Télécharger le catalogue](https://raw.githubusercontent.com/Juniwa-dev/juniwa-bridge/9d75480c4c96968be4660efa277542918664a6d2/docs/docker/juniwa-bridge-free.yaml) · SHA-256 `0f81f23f137259b2011651adfc21bbea1186f6f1461ac91bd81e3179c44aaada`

Tested with Docker Desktop MCP Toolkit 0.44.3 on Windows. The catalog contains the Bridge Free read-only server. No token or credential is embedded in the YAML.

Testé avec Docker Desktop MCP Toolkit 0.44.3 sous Windows. Le catalogue contient le serveur Bridge Free en lecture seule. Le YAML ne contient ni jeton ni identifiant de connexion.
