---
title: Take stage and prod into use
description: How to create a schema or a volume in stage and prod from the config repo, and how to set group members and data sources there.
diataxis: how-to
icon: lucide/construction
---

# Take stage and prod into use

This guide shows how to choose which environments a schema or a volume is created in: dev,
stage or prod. You do it from your team's config repo. Each environment is its own
workspace, and the same files describe all of them.

## Before you begin

Dataspeilet has to switch the environment on for your config repo. A pull request then gets
a plan comment for that environment, for example `Plan: prod`. If you do not get that
comment, ask in
[#dig-dataspeilet-support](https://oslokommune.slack.com/archives/C01DE13PLDP).

## Put a schema in another environment

1. On a new branch, open `workspace/<color>/schemas.yml` and add the environment to the
   schema's list.

    ```yaml
    schemas:
      sales:
        environments: [dev, prod]
    ```

2. Do the same for the schema's volumes in `workspace/<color>/volumes.yml`. A volume can
   only be in environments where its schema is.
3. Open a pull request. Read the plan comment for the new environment: it shows
   `➕ New schema`, and the comment for dev shows "No changes".
4. Get a review from your team, and merge. Each environment is deployed on its own.

The grants on the schema are the same in every environment. A grant to a group gives access
to the members of the group in that environment.

## Set the members and data sources of the environment

Group members and data sources are written per environment, because they differ between
dev and prod.

1. In `workspace/groups.yml`, fill in the groups under the new environment. See
   [Manage group members](administrere-gruppemedlemmer.md).

    ```yaml
    environments:
      dev:
        mitt-team_DATAANALYTIKERE:
          - jane.doe@oslo.kommune.no
      prod:
        mitt-team_DATAANALYTIKERE:
          - john.doe@oslo.kommune.no
    ```

2. In `workspace/data_sources.yml`, add the data sources under the new environment. See
   [Add a data source](legge-til-datakilde.md).

## Take a schema out of an environment

Removing an environment from the list deletes the schema there. Follow
[Delete a schema](opprette-skjema-og-gi-tilgang.md#delete-a-schema).

## Troubleshooting

| What you see | Do this |
|---|---|
| No plan comment for the environment | Dataspeilet has not switched the environment on for your config repo. Ask in [#dig-dataspeilet-support](https://oslokommune.slack.com/archives/C01DE13PLDP) |
| `environments can only be dev, stage and prod ([] = off).` | use only `dev`, `stage` and `prod` in the list |
| `A volume's environments must also be in its schema's environments` | add the environment to the schema too, or remove it from the volume |
| The plan for the new environment gives nobody access | the groups have no members in that environment. Fill in `workspace/groups.yml` |

## Related content

- [Read the plan on a pull request](lese-pull-request-planen.md)
- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md): all files and fields
- [Deploy to production with GitHub Actions](../utvikle-og-deploye/deploye-til-produksjon.md):
  the team's code, not its config
