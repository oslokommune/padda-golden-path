---
title: Create a schema and give access
description: How to add a schema in the config repo, give a group or a person access to it, and delete it again.
diataxis: how-to
icon: lucide/construction
---

# Create a schema and give access

This guide shows how to add a schema in your team's config repo, give access to it, and
delete it.

## Create a schema

1. Pick the color that matches the data: `green`, `yellow` or `red`. See
   [Classification of sensitivity](../../om-plattformen/konsepter/klassifisering-sensitivitet.md).
2. On a new branch, open `workspace/<color>/schemas.yml` and add the schema under `schemas:`.

    ```yaml
    schemas:
      sales:
        environments: [dev]
        comment: Sales data.
    ```

    - The name, here `sales`: lowercase letters, digits and `_`, starting with a letter.
    - `environments` says where the schema is created: `dev`, `stage`, `prod`. It is
      required. `[]` means it is not created anywhere.
    - `comment` says what the schema is for. It is shown in Databricks.

    To switch on one of the schemas that a new config repo comes with (`bronze`, `silver`,
    `gold`), change its `environments: []` to `environments: [dev]`.

3. Open a pull request. The plan comment shows `➕ New schema`. See
   [Read the plan on a pull request](lese-pull-request-planen.md).
4. Get a review from your team, and merge. The schema exists when the Deploy run is green.

## Give access

1. Add a grant to the schema: who (`principal`) and what they may do (`privileges`).

    ```yaml
    schemas:
      sales:
        environments: [dev]
        comment: Sales data.
        grants:
          - principal: mitt-team_DATAANALYTIKERE
            privileges: [USE_SCHEMA, SELECT]
          - principal: fornavn.etternavn@oslo.kommune.no
            privileges: [USE_SCHEMA, SELECT, MODIFY]
    ```

2. Choose the principal.

    | Principal | Use it for |
    |---|---|
    | One of the team's groups | most access: people come and go, the group stays |
    | An email | one person who is not in a group |
    | An application ID | a service principal, for example for a job |

3. Choose the privileges.

    | To let them | Give |
    |---|---|
    | read tables | `USE_SCHEMA`, `SELECT` |
    | also change data | add `MODIFY` |
    | also create tables | add `CREATE_TABLE` |
    | also create volumes | add `CREATE_VOLUME` |

4. Open a pull request. The plan comment has one `🔑` line per person who gets access. A
   grant to a group gives one line per member of the group.
5. Get a review, and merge.

To take access away, remove the grant, or the privilege, and merge. The plan comment shows
`🔒`.

!!! warning "Access given by hand is removed"
    The grants in the file are all the grants on the schema. Access that someone gave by
    hand in Databricks is removed at the next deploy. Put it in the file to keep it.

## Delete a schema

1. Drop or move the tables and volumes in the schema. A schema that still has content is
   not deleted.
2. Remove the schema from `schemas.yml`, or set `environments: []` to keep the definition.
   Remove its volumes from `volumes.yml` in the same pull request.
3. Open a pull request. The plan comment starts with a warning box that names the schema.
4. Merge. The Deploy run stops at "Check for deletes", and nothing is changed.
5. In GitHub, go to **Actions**, then **Deploy**, then **Run workflow**. Pick the branch
   `main`, tick the box marked **allow_delete**, and run it.

    ![The Run workflow menu on the Deploy page, with the branch main and the allow_delete box](../images/config-repo-allow-delete.png)

If the warning box names a schema you did not mean to delete, put it back in the file before
you merge.

## Troubleshooting

| What you see | Do this |
|---|---|
| `Schema and volume names: lowercase letters, digits and "_", starting with a letter.` | rename the schema, for example `Sales-2026` to `sales_2026` |
| `environments can only be dev, stage and prod ([] = off).` | use only `dev`, `stage` and `prod` in `environments` |
| `A grant's principal must be an email, a service principal application ID or one of the team's groups` | check the spelling of the group name against `workspace/groups.yml` |
| `Schema privileges can only be: ...` | use a privilege from the [list](../../referanse/selvbetjening-config-repo.md#privileges-on-a-schema) |
| The deploy fails with "Could not find principal" | the email does not exist in Databricks. Correct it in a new pull request |
| The deploy with `allow_delete` fails | the schema still has tables or volumes. Drop them and run the deploy again |

## Related content

- [Create a volume](opprette-volum.md)
- [Manage group members](administrere-gruppemedlemmer.md)
- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#schemasyml): the fields of `schemas.yml` and
  all the privileges
- [Selvbetjening config repo](../../om-plattformen/konsepter/selvbetjening-config-repo.md): why it works this way
