---
title: Read the plan on a pull request
description: How to review a change in the config repo with the plan comment, handle a failed plan or a delete warning, and check the deploy after the merge.
diataxis: how-to
icon: lucide/construction
---

# Read the plan on a pull request

This guide shows how to review a pull request in your team's config repo with the plan
comment, and how to check the deploy afterwards.

## Review the plan

1. Open the pull request and find the comment `Plan: <environment>`. There is one comment
   per environment, and it is updated on every push.
2. Read the status line.

    | Status line | Do this |
    |---|---|
    | 🟩 No changes | nothing happens in this environment. Check that this is what you expect |
    | 🟧 ... to add, ... to change, ... to destroy | read the table below the line |
    | ❌ Terraform plan failed | see [Fix a failed plan](#fix-a-failed-plan) |

3. Read the table line by line, and compare it with what the pull request is meant to do.
   An example:

    | Where | What changes |
    |---|---|
    | **Green catalog** | ➕ New schema `sales` |
    | | 🔑 `jane.doe@oslo.kommune.no` gets `SELECT`, `USE_SCHEMA` on schema `sales` |
    | **Groups** | 👤 `john.doe@oslo.kommune.no` added to `mitt-team_DATAANALYTIKERE` |

4. Check each line by its sign.

    | Sign | Means | Check |
    |---|---|---|
    | ➕ | something new: a schema, a volume, access to the workspace, a data source | is it in the right color and the right environment? |
    | 🔑 | someone gets access | should this person have it, and no more than this? |
    | 🔒 | someone loses access | is that intended? |
    | ✏️ | something changes, for example privileges or a comment | does it match the pull request? |
    | 👤 / ➖ | a person is added to or removed from a group | is it the right person and the right group? |
    | ⚠️ | something is deleted, or a person loses access to the workspace | stop, and confirm with the author |

5. Look for lines you did not expect, and for changes in an environment you did not mean
   to touch.
6. Approve when the table matches the intent of the pull request.

Review the plan and not only the YAML. One changed line in `groups.yml` can give a person
access to many schemas, and only the plan shows that.

## Fix a failed plan

A mistake in the files shows up in the pull request itself, in one of two places.

| Where | What it catches |
|---|---|
| The plan comment, with the status line ❌ Terraform plan failed | a name, an environment, a principal or a privilege that breaks a rule |
| The check **Validate**, in the list of checks at the bottom of the pull request | YAML that is not valid, an unknown file or folder in `workspace/`, a wrong shape in `groups.yml` |

1. For a failed plan, open **Show error** in the comment. For a failed check, click
   **Validate** in the list of checks.
2. Find the message. It names the rule that was broken, for example a principal that is not
   one of the team's groups. The guide for each task has a troubleshooting table with the
   common messages.
3. Correct the file and push. The comment and the check are updated.

To catch what **Validate** checks before you push, run `make check` in the repository. The
rules of the plan are only checked in the pull request.

## Handle a delete warning

A plan that deletes a schema or a volume starts with a warning box that lists what is
deleted.

- If the delete is not intended, put the schema or volume back in the file and push.
- If it is intended, merge. The deploy then stops before it deletes anything. Finish the
  delete as described in
  [Delete a schema](opprette-skjema-og-gi-tilgang.md#delete-a-schema) or
  [Delete a volume](opprette-volum.md#delete-a-volume).

## Check the deploy after the merge

1. In GitHub, go to **Actions** and open the **Deploy** run for your merge.
2. Read the summary. It has one part per environment, `Deploy: <environment>`, with the same
   table as the plan comment.
3. If the run is red, open the failed step.

    | The run fails at | Cause | Do this |
    |---|---|---|
    | Check for deletes | the merge deletes a schema or a volume | run **Deploy** by hand on `main` with **allow_delete** ticked, or put it back in the file |
    | Terraform apply | an email that does not exist in Databricks | correct the email in a new pull request |
    | Terraform apply, with `allow_delete` | the schema still has tables or volumes | drop them, and run the deploy again |

## Related content

- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#the-plan-comment): the plan comment in the
  reference
- [Selvbetjening config repo](../../om-plattformen/konsepter/selvbetjening-config-repo.md#trade-offs-and-limitations):
  what the plan cannot see
- [Create a schema and give access](opprette-skjema-og-gi-tilgang.md)
- [Manage group members](administrere-gruppemedlemmer.md)
