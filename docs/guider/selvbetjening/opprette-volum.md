---
title: Create a volume
description: How to add a volume for files to a schema in the config repo, give access to it, and delete it again.
diataxis: how-to
icon: lucide/construction
---

# Create a volume

This guide shows how to add a volume, a folder for files inside a schema, in your team's
config repo.

A volume is for the team's own files. Files from an outside system arrive in the landing
zone, see [Add a data source](legge-til-datakilde.md).

## Before you begin

The schema must be in `workspace/<color>/schemas.yml`, in the environments where you want
the volume. See [Create a schema and give access](opprette-skjema-og-gi-tilgang.md).

## Create the volume

1. On a new branch, open `workspace/<color>/volumes.yml`. Add the volume under `volumes:`,
   and then under its schema.

    ```yaml
    volumes:
      silver:
        exports:
          environments: [dev]
          comment: Files for the silver step.
          grants:
            - principal: mitt-team_DATAANSVARLIGE
              privileges: [READ_VOLUME, WRITE_VOLUME]
    ```

    - `silver` is the schema, and `exports` is the name of the volume. The name follows the
      same rule as a schema name, and it must be unique in its schema.
    - `environments` says where the volume is created. Use only environments that the
      schema is in too.
    - `comment` says what the volume is for. It is shown in Databricks.

2. Choose the privileges: `READ_VOLUME` to read files, `WRITE_VOLUME` to add, change and
   delete files.
3. Check that each principal also has `USE_SCHEMA` on the schema, in `schemas.yml`.
4. Open a pull request. The plan comment shows `➕ New volume`.
5. Get a review from your team, and merge.

The files are then at `/Volumes/<catalog>/<schema>/<volume>/`, for example
`/Volumes/mitt_team_dev_green/silver/exports/`.

## Delete a volume

!!! warning "The files are deleted with the volume"
    A volume is deleted also when it has files in it. Copy what you need first.

1. Remove the volume from `volumes.yml`, or set `environments: []` to keep the definition.
2. Open a pull request. The plan comment starts with a warning box that names the volume.
3. Merge. The Deploy run stops at "Check for deletes", and nothing is changed.
4. In GitHub, go to **Actions**, then **Deploy**, then **Run workflow**. Pick the branch
   `main`, tick the box marked **allow_delete**, and run it. The menu is shown in
   [Delete a schema](opprette-skjema-og-gi-tilgang.md#delete-a-schema).

## Troubleshooting

| What you see | Do this |
|---|---|
| `Each schema the volumes are listed under must be in the same catalog's schemas.` | add the schema to `schemas.yml` in the same color folder, or correct its name |
| `A volume's environments must also be in its schema's environments` | add the environment to the schema, or remove it from the volume |
| `Volume privileges can only be: READ_VOLUME, WRITE_VOLUME, APPLY_TAG.` | move table privileges such as `SELECT` to the schema in `schemas.yml` |

## Related content

- [Create a schema and give access](opprette-skjema-og-gi-tilgang.md)
- [Read the plan on a pull request](lese-pull-request-planen.md)
- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#volumesyml): the fields of `volumes.yml` and
  the privileges
