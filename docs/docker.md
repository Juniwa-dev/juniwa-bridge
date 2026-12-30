# Bridge Free with Docker Desktop

[Français](#français) · [Bridge Free on JUNIWA](https://www.juniwa.fr/en/bridge) · [Docker Hub](https://hub.docker.com/r/juniwadev/bridge-free) · [MCP Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers/fr.juniwa%2Fbridge-free/versions/0.1.0)

## English

**Before you start.** Use Docker Desktop with MCP Toolkit enabled. Bridge Free must be running on the Windows PC you want to use, paired with your Free account in [Mon JUNIWA](https://mon.juniwa.fr/espace-client/bridge). Allow one folder with a sample file. If Windows SmartScreen blocks the Bridge installer, stop and [contact support](mailto:support@juniwa.fr).

1. In **Docker Desktop → MCP Toolkit → Catalog → Import catalog**, paste `docker.io/juniwadev/bridge-free:0.1.0` and choose **Import**. See the [Docker import guide](https://docs.docker.com/ai/mcp-catalog-and-toolkit/catalog/#import-a-custom-catalog).
2. In the imported catalog, choose **JUNIWA Bridge Free** and add it to a new profile.
3. In the server’s **Configuration → OAuth**, start authorization. Sign in with your Free account in the browser, choose the paired PC, and approve access. The browser returns to Docker.
4. Connect your MCP client to the new profile and ask it to read the sample file. A file outside the approved folder should be refused.

## Français

**Avant de commencer.** Active MCP Toolkit dans Docker Desktop. Bridge Free doit tourner sur le PC Windows à utiliser et être appairé à ton compte Free dans [Mon JUNIWA](https://mon.juniwa.fr/espace-client/bridge). Autorise un dossier avec un fichier de test. Si Windows SmartScreen bloque l’installeur Bridge, arrête-toi à l’alerte et [contacte l’assistance](mailto:support@juniwa.fr).

1. Dans **Docker Desktop → MCP Toolkit → Catalog → Import catalog**, colle `docker.io/juniwadev/bridge-free:0.1.0`, puis clique sur **Import**. Voir le [guide d’import Docker](https://docs.docker.com/ai/mcp-catalog-and-toolkit/catalog/#import-a-custom-catalog).
2. Dans le catalogue importé, sélectionne **JUNIWA Bridge Free** et ajoute-le à un nouveau profil.
3. Dans **Configuration → OAuth** du serveur, lance l’autorisation. Connecte-toi avec ton compte Free dans le navigateur, choisis le PC appairé et autorise l’accès. Le navigateur revient à Docker.
4. Relie ton client MCP au nouveau profil et demande-lui de lire le fichier de test. Une lecture hors du dossier autorisé doit être refusée.

## PowerShell (optional local fallback) / PowerShell (solution locale facultative)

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

Public catalog import and OAuth tested with Docker MCP Toolkit 0.44.3 on Windows and a fresh profile. The catalog contains the Bridge Free read-only server. No token or credential is embedded in the YAML.

Import du catalogue public et OAuth testés sous Windows avec Docker MCP Toolkit 0.44.3 et un profil vierge. Le catalogue contient le serveur Bridge Free en lecture seule. Le YAML ne contient ni jeton ni identifiant de connexion.
