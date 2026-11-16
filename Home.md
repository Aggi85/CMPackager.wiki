# CMPackager (fork)

CMPackager automates software packaging for Microsoft Configuration Manager (SCCM/MECM): it downloads a new version, creates the application, deployment type and detection method, distributes the content, deploys it in phases and informs the people responsible.

This fork is based on [asjimene/CMPackager](https://github.com/asjimene/CMPackager) 20.05.06.0 and adds, among other things, recipe validation, rollback on failure, phased deployments counted in business days, HTML mail templates and safer handling of recipe values. See the [CHANGELOG](https://github.com/Aggi85/CMPackager/blob/main/CHANGELOG.md) for details and the [Releases](https://github.com/Aggi85/CMPackager/releases) for downloads.

> The documentation of this fork is written in **German**. The pages below are the reference; this wiki only points to them.

## Documentation

| Topic | Document |
|---|---|
| Overview, installation, running CMPackager | [README.md](https://github.com/Aggi85/CMPackager/blob/main/README.md) |
| **Recipe reference** – every recipe field, required fields per deployment type, detection clauses, requirements, script variables, how to add a new product | [docs/REZEPTE.md](https://github.com/Aggi85/CMPackager/blob/main/docs/REZEPTE.md) |
| Recipe template – a short working skeleton, fill in every `{{...}}` | [Templates/RecipeTemplate.xml](https://github.com/Aggi85/CMPackager/blob/main/Templates/RecipeTemplate.xml) |
| Technical documentation – processing steps, preferences, rollback, mails, functions | [docs/TECHNIK.md](https://github.com/Aggi85/CMPackager/blob/main/docs/TECHNIK.md) |
| Analysis of recipe handling and fixed findings | [docs/ANALYSE-REZEPTE.md](https://github.com/Aggi85/CMPackager/blob/main/docs/ANALYSE-REZEPTE.md) |
| Original upstream description | [README.upstream.md](https://github.com/Aggi85/CMPackager/blob/main/README.upstream.md) |

## Quick start for a new recipe

1. Copy `Templates\RecipeTemplate.xml` to `Recipes\<Product>.xml`.
2. Replace every `{{...}}` placeholder and delete what you do not need (see the recipe reference).
3. Check the recipe: `.\Test-Recipe.ps1 -Path .\Recipes\<Product>.xml` – leftover placeholders are reported as errors.
4. Run CMPackager for this recipe only: `.\CMPackager.ps1 -SingleRecipe '<Product>.xml'`.
