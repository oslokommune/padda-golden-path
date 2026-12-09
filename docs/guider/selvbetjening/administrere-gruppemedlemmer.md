---
title: Manage group members
description: How to add and remove people in the team's groups in the config repo, and so give or take away access to the workspace and its data.
diataxis: how-to
icon: lucide/construction
---

# Manage group members

This guide shows how to add a person to one of your team's groups, and how to remove them,
in the config repo. The groups are local groups in your team's Databricks workspace, and
Dataspeilet creates them. A member of a group can open the workspace and gets every grant
that is given to the group in `schemas.yml` and `volumes.yml`.

## Before you begin

The person must exist as a user in Databricks. Users come from Entra ID, see
[How to get access](../../kom-i-gang/slik-faar-du-tilgang.md).

## Add a person

1. On a new branch, open `workspace/groups.yml`.
2. Add the email under the group, in the right environment.

    ```yaml
    environments:
      dev:
        mitt-team_WORKSPACE_ADMINS: []
        mitt-team_DATAANALYTIKERE:
          - jane.doe@oslo.kommune.no
          - john.doe@oslo.kommune.no
        mitt-team_DATAANSVARLIGE: []
    ```

    A group without members is written as `[]`.

3. Open a pull request, and check the plan comment. For a new person it shows:
    - `👤` the person is added to the group
    - `➕` the person gets access to the workspace, if they did not have it
    - `🔑` one line for each schema and volume the group has access to
4. Get a review from your team, and merge.

## Remove a person

1. Remove the email from the group in `workspace/groups.yml`.
2. Open a pull request, and check the plan comment. It shows `➖` for the group and `🔒` for
   the access the person loses.
3. Get a review, and merge.

!!! warning "Removed from every group means no workspace access"
    A person who is no longer in any of the groups loses access to the workspace. The plan
    comment then shows `⚠️ ... loses access to the workspace`.

## Troubleshooting

| What you see | Do this |
|---|---|
| `members must be a list (use [] for none)` | write `[]` after a group that has no members |
| `unknown environment(s)` | use `dev`, `stage` or `prod` |
| The deploy fails with "Principal not found in account" | the email does not exist in Databricks. Nobody was created or invited. Correct the email in a new pull request |
| A person is in the group in Databricks, but not in `groups.yml` | they were added by hand in Databricks. The config repo removes only the members that it added itself. A workspace admin has to remove them in Databricks |

## Related content

- [Create a schema and give access](opprette-skjema-og-gi-tilgang.md): give a group access
  to data
- [Selvbetjening config repo](../../om-plattformen/konsepter/selvbetjening-config-repo.md#groups-today-and-where-they-are-going):
  why the groups work this way
- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#groupsyml): the rules for `groups.yml`
- [Roles and permissions](../../referanse/roller-og-rettigheter.md)
