# Backend

Only when the brief needs saved or shared data, sign-in, or a secret the browser can't hold.
A static site with data files in the repo needs no backend.

## Layout

```
web/                    the React site (references/frontend.md)
api/
  <Name>.Api/           ASP.NET Core minimal API
  <Name>.Api.Tests/     xUnit, through WebApplicationFactory
  <Name>.slnx
```

- Use the current LTS .NET, minimal API endpoints grouped by feature, and `TypedResults`. Add
  `/api/health`.
- CORS: allow exactly `https://<subdomain>.ryangano.com` and the local dev origin. The list
  comes from configuration, never a wildcard.
- Validate every input. Add the built-in rate limiter to anything that writes. Return problem
  details and never leak exception text.
- Sign-in: use what the brief asks for, verified server-side (`JwtBearer` against the identity
  provider). Never roll your own passwords.
- The site reads the API address from a `VITE_API_URL` repository variable.

## Hosting and deploy

Azure App Service, deployed from `.github/workflows/deploy-api.yml` on pushes to `main` that touch
`api/**`: `dotnet test`, then `dotnet publish`, then `azure/login` with OIDC (a federated
credential trusting `repo:RyanGano/<repo>:ref:refs/heads/main`, so no GitHub environment on that
job), then `azure/webapps-deploy`. Client, tenant, subscription and app name are repository
variables.

Creating the Azure resources (resource group, plan, app, any database, the federated
credential) needs the user's account: walk them through it with the `wizard` skill, or run the
`az` commands yourself if they're signed in, after confirming what will be created and what it
costs.

## Keep infrastructure out of public git

Resource names, hostnames of datastores, connection strings, subscription and tenant IDs belong
in GitHub variables or secrets and in App Service settings. They never go in tracked files of a
public repo. If the user keeps private notes about the setup, offer the `backup-private-data`
skill.
