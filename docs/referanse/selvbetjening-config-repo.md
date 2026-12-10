---
title: Selvbetjening config repo
description: The files in a team's config repo, their fields, the allowed privileges, the checks on a pull request and the signs in the plan comment.
diataxis: reference
icon: lucide/construction
---

# Selvbetjening config repo

This page lists the files a team edits in its config repo, the fields in each file, and the
checks that run on them. For why it works this way, see
[Selvbetjening config repo](../om-plattformen/konsepter/selvbetjening-config-repo.md).
For the steps of each task, see the guides under "Selvbetjening", starting with
[Read the plan on a pull request](../guider/selvbetjening/lese-pull-request-planen.md).

## Files

The team edits only the files in `workspace/`.

```
workspace/
├── green/
│   ├── schemas.yml
│   └── volumes.yml
├── yellow/
│   ├── schemas.yml
│   └── volumes.yml
├── red/
│   ├── schemas.yml
│   └── volumes.yml
├── groups.yml
└── data_sources.yml
```

| File | Contains | Split by |
|---|---|---|
| `workspace/<color>/schemas.yml` | schemas and who has access to them | `environments` on each schema |
| `workspace/<color>/volumes.yml` | volumes and who has access to them | `environments` on each volume |
| `workspace/groups.yml` | the members of the team's groups | one block per environment |
| `workspace/data_sources.yml` | the outside systems that may send files to the landing zone | one block per environment |

A folder in `workspace/` can only be `green`, `yellow` or `red`, and it can only hold
`schemas.yml` and `volumes.yml`.

Everything outside `workspace/` comes from the template and is reviewed by Dataspeilet:
`.github/`, `services/`, `package-config.yml` and `packages.yml`.

## Catalogs

Each color folder belongs to one catalog. Dataspeilet creates the catalogs.

| Folder | Catalog | Meant for |
|---|---|---|
| `workspace/green` | `<prefix>_<environment>_green` | open data |
| `workspace/yellow` | `<prefix>_<environment>_yellow` | internal data |
| `workspace/red` | `<prefix>_<environment>_red` | sensitive or personal data |

## `schemas.yml`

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

| Field | Required | Value |
|---|---|---|
| name (the key) | yes | lowercase letters, digits and `_`, starts with a letter, at most 63 characters |
| `environments` | yes | a list with any of `dev`, `stage`, `prod`. `[]` means the schema is not created anywhere |
| `comment` | no | text shown on the schema in Databricks |
| `grants` | no | a list of `principal` and `privileges`, see [Grants](#grants) |

A new config repo comes with the schemas `bronze`, `silver` and `gold` in each color, all
with `environments: []`, so none of them is created until the team adds an environment.

For the steps, see [Create a schema and give access](../guider/selvbetjening/opprette-skjema-og-gi-tilgang.md). To
create a schema in more environments, see
[Take stage and prod into use](../guider/selvbetjening/ta-i-bruk-stage-og-prod.md).

## `volumes.yml`

Volumes are listed under their schema.

```yaml
volumes:
  bronze:
    files:
      environments: [dev]
      comment: Raw files.
      grants:
        - principal: mitt-team_DATAANSVARLIGE
          privileges: [READ_VOLUME, WRITE_VOLUME]
```

| Field | Required | Value |
|---|---|---|
| schema (the first key) | yes | a schema in `schemas.yml` in the same folder |
| name (the second key) | yes | same rule as a schema name. Unique in its schema |
| `environments` | yes | a list with any of `dev`, `stage`, `prod`. Only environments that the schema also lists |
| `comment` | no | text shown on the volume in Databricks |
| `grants` | no | a list of `principal` and `privileges`, see [Grants](#grants) |

A volume is a managed volume: Databricks stores its files in the managed storage of its
schema, see [What are Unity Catalog volumes?](https://docs.databricks.com/aws/en/volumes/).
The path is `/Volumes/<catalog>/<schema>/<name>/`.

For the steps, see [Create a volume](../guider/selvbetjening/opprette-volum.md).

## Grants

A grant has two fields.

| Field | Value |
|---|---|
| `principal` | one of the team's groups, the email of a person, or the application ID of a service principal |
| `privileges` | a list of privileges from the tables below |

A grant to a group is given to each person listed under that group in `groups.yml`. A person
who gets privileges from several grants on the same schema or volume gets all of them.

!!! note "The file holds all the grants"
    The grants in the file are all the grants on that schema or volume. A grant that is
    given by hand in Databricks is removed at the next deploy.

### Privileges on a schema

| Privilege | Lets the principal |
|---|---|
| `USE_SCHEMA` | see the schema. Needed for everything else |
| `SELECT` | read tables |
| `MODIFY` | add, change and delete data in tables |
| `CREATE_TABLE` | create tables |
| `CREATE_VOLUME` | create volumes |
| `READ_VOLUME` | read files in the volumes of the schema |
| `WRITE_VOLUME` | add, change and delete files in the volumes of the schema |

Also allowed: `CREATE_FUNCTION`, `CREATE_MODEL`, `CREATE_MATERIALIZED_VIEW`, `EXECUTE`,
`REFRESH` and `APPLY_TAG`. Any other privilege, for example `ALL_PRIVILEGES` or `MANAGE`,
fails the pull request. What each privilege allows is described in the
[Unity Catalog privileges reference](https://docs.databricks.com/aws/en/data-governance/unity-catalog/manage-privileges/privileges)
from Databricks.

### Privileges on a volume

| Privilege | Lets the principal |
|---|---|
| `READ_VOLUME` | read files |
| `WRITE_VOLUME` | add, change and delete files |
| `APPLY_TAG` | tag the volume |

The principal also needs `USE_SCHEMA` on the volume's schema, see
[READ VOLUME](https://docs.databricks.com/aws/en/data-governance/unity-catalog/manage-privileges/privileges#read-volume)
in the Databricks reference.

## `groups.yml`

```yaml
environments:
  dev:
    mitt-team_WORKSPACE_ADMINS: []
    mitt-team_DATAANALYTIKERE:
      - fornavn.etternavn@oslo.kommune.no
    mitt-team_DATAANSVARLIGE: []
```

| Field | Value |
|---|---|
| environment | `dev`, `stage` or `prod` |
| group | one of the team's three groups: `<team>_WORKSPACE_ADMINS`, `<team>_DATAANALYTIKERE`, `<team>_DATAANSVARLIGE` |
| members | a list of emails. `[]` for no members |

- A member must be a user that exists in the Databricks account. Service principals and
  other groups cannot be members.
- A person who is listed in a group is also added to the workspace.
- A person who is removed from every group loses access to the workspace.
- A person who was added to a group by hand in Databricks is not removed.
- Being a member of `<team>_WORKSPACE_ADMINS` does not make a person a workspace admin.

For the steps, see [Manage group members](../guider/selvbetjening/administrere-gruppemedlemmer.md).

## `data_sources.yml`

```yaml
environments:
  dev:
    booking:
      trusted_principal_arns:
        - arn:aws:iam::123456789012:root
      confidentiality: [green]
```

| Field | Required | Value |
|---|---|---|
| environment | yes | `dev`, `stage` or `prod`. `{}` for no data sources |
| name (the key) | yes | lowercase letters, digits and `-`, at most 31 characters |
| `trusted_principal_arns` | yes | a list of IAM ARNs: the AWS accounts or roles of the sending system |
| `confidentiality` | no | a list with any of `green`, `yellow`, `red`. Default is all three |

Each data source gets an IAM role named `<workspace>-<name>-ingest`. The role can list,
read, write and delete files under `<name>/<confidentiality>/` in the landing zone bucket,
see [Landing zone](landing-zone.md).

A data source can only have the two fields `trusted_principal_arns` and `confidentiality`.
A field with another name, for example a misspelled `confidentiality`, fails the pull
request. Without this check the misspelled field would be ignored, and the data source
would get the default: all three colors.

For the steps, see [Add a data source](../guider/selvbetjening/legge-til-datakilde.md).

## Checks

| When | What is checked |
|---|---|
| `make check` on your own machine | the YAML is valid, the folders and files in `workspace/` are the allowed ones, and `groups.yml` has known environments and lists of members |
| Pull request | the same checks, and a Terraform plan for each environment with the rules for names, environments, principals and privileges |
| Deploy after the merge | that every email exists in Databricks, and that no schema or volume is deleted without `allow_delete` |

`make check` needs `uv`, `yq` (mikefarah, version 4) and `terraform`, and no login.

An email that does not exist in Databricks passes the pull request. The deploy fails on it,
and nobody is created or invited.

## The plan comment

A pull request gets one comment per environment, titled `Plan: <environment>`. It is updated
on every push.

| Status line | Means |
|---|---|
| 🟩 Terraform plan succeeded: No changes | nothing changes in this environment |
| 🟧 Terraform plan succeeded: 2 to add, 1 to change, 0 to destroy. | something changes. The table below the line says what |
| ❌ Terraform plan failed | a check failed. The message is under "Show error" |

The numbers count Terraform resources, not lines in the table. All the grants on one schema
are one resource.

| Sign | Means |
|---|---|
| ➕ | something new: a schema, a volume, access to the workspace, a data source |
| 🔑 | a principal gets access |
| 🔒 | a principal loses access |
| ✏️ | something changes, for example privileges or a comment |
| 👤 | a person is added to a group |
| ➖ | a person is removed from a group |
| ⚠️ | a schema, volume or data source is deleted, or a person loses access to the workspace |

When a schema or a volume would be deleted, the comment starts with a warning box that
lists them.

For how to review with it, see
[Read the plan on a pull request](../guider/selvbetjening/lese-pull-request-planen.md).

## The Deploy workflow

| Trigger | What it does |
|---|---|
| Pull request | makes the plan and writes the plan comment. Changes nothing |
| Merge to `main` | makes a new plan and applies it, once per environment |
| Run by hand on `main` | the same as a merge. With `allow_delete` ticked, it also deletes schemas and volumes |

## Related content

- [Selvbetjening config repo](../om-plattformen/konsepter/selvbetjening-config-repo.md): why it works this way
- [Create a schema and give access](../guider/selvbetjening/opprette-skjema-og-gi-tilgang.md)
- [Roles and permissions](roller-og-rettigheter.md): what each role can do
- [Landing zone](landing-zone.md): the bucket that data sources send to
