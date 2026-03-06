### Naming

When creating a new project we use this naming convention:
- All Backend services: `[project-name]-service`
- All Frontend UI's: `[project-name]-ui`

### Environments

We have 3 environments;
- Development: Used mainly for the initial test of a new feature and to work in a non-local environment.
- Staging: Used mainly for UAT tests across teams.
- Production: Used for sharing our project with the users.

1. Create each environment in your Github repo settings.

### Azure Subscriptions

All the projects of the Bliv Kunde team is hostet in the `sales` subscriptions (prod and non-prod)
- Sales Production:https://portal.azure.com/#@clevercpms.onmicrosoft.com/resource/subscriptions/c3b40324-e861-499f-ad53-ed133d7f995e/overview
- Sales Non-production: https://portal.azure.com/#@clevercpms.onmicrosoft.com/resource/subscriptions/a3ed1914-19af-422c-b942-e68e35f2250d/overview

Sales Production = Production Environment
Sals Non-production = Development & Staging Environment

### Creating Priviliges

To create/deploy Azure resources you need permissions for your application in order to do so. For that we use Service Principals.

1. Create a Service Connection for each environment by following [this guide](https://github.com/cleveras-platform/gh-serviceconnections)
2. Remember the output (Client ID, Tenant ID, Subscription ID)
3. Find your new service principals in portal.azure.com and copy the Object IDs (this is the Service Principal ID).
4. Create a new PR for this repo (.github) and add the service principal IDs to the respective `non-production` and `production` environments JSONs.
5. When merged the Github Action will assign the needed roles to your service principals.
6. For each of your environment create 3 secrets; `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` and set the values to the respective values from your service principals.
7. You are now able to run `az login` in your Github Workflows and provision resources.
