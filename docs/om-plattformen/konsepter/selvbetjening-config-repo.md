---
title: Selvbetjening config repo
description: Why a team manages its schemas, access, group members and data sources in its own config repo, and how the work is split between the team and Dataspeilet.
diataxis: explanation
icon: lucide/construction
---

# Selvbetjening config repo

A selvbetjening config repo, config repo for short, is a GitHub repository where a team
describes its own setup in Databricks in YAML files: schemas and volumes, who has access to them, who is in the team's groups, and
which outside systems may send files to the landing zone. A change is made with a pull
request, and it is set up automatically after the merge. This page explains why it works
this way, who owns what, and which limits are there on purpose.

For the steps of each task, see the guides under "Selvbetjening", starting with
[Read the plan on a pull request](../../guider/selvbetjening/lese-pull-request-planen.md).
For the files and their fields, see the
[reference](../../referanse/selvbetjening-config-repo.md).

## The big picture

```mermaid
flowchart LR
    A["Edit YAML<br>on a branch"] --> B["Pull request"]
    B --> C["Checks and a plan<br>as a comment"]
    C --> D["Review<br>by your team"]
    D --> E["Merge"]
    E --> F["Deploy to<br>Databricks and AWS"]
```

Each team has one config repo, created from a template that Dataspeilet maintains.

!!! warning "Edit only the files in `workspace/`"
    The team edits only the files in the `workspace/` folder. Everything else in the
    repository, the Terraform code and the GitHub Actions workflows, comes from the
    template and reads those files. A change outside `workspace/` needs a review from
    Dataspeilet, and it is overwritten at the next update of the template.

The pull request is the centre of it. When one is opened, the files are checked and a plan
is posted as a comment. The plan says in plain words what would change, for example that a
person gets read access to a schema. Nothing has changed at that point. The change happens
after the merge.

## Why a repository and not a request

Before the config repo, a team asked Dataspeilet for a new schema, a new sender for the
landing zone, or a new member in a group. That works, but it has a cost on both sides: the
team waits, and Dataspeilet spends its time on changes that the team understands better
than Dataspeilet does. The team knows which schemas it needs and who should read them.

With the config repo, the decision is made where the knowledge is. The team writes the
change, the team reviews it, and nobody waits for another team.

Working through a repository has three more benefits:

- **A history.** Every change has an author, a reviewer and a date. "Who gave this person
  access, and when?" is answered by the Git log.
- **A review before the change.** A second person in the team reads the plan before
  anything happens. A wrong group name or a missing line shows up as an error in the pull
  request, not as a surprise in Databricks.
- **The same setup in every environment.** A schema is described once and switched on per
  environment, so dev, stage and prod do not drift apart.

## Who owns what

Dataspeilet builds the house and the rooms. The team decides what goes in each room and who
gets a key.

| | Dataspeilet | Your team, in the config repo |
|---|---|---|
| Workspace | creates it: network, compute, budget | works in it |
| Catalogs (green, yellow, red) | creates them | creates schemas and volumes inside them |
| Access to data | lets everyone in the workspace use the catalogs | decides who gets access to each schema and volume |
| Groups | creates the team's three groups | decides who is in them |
| Landing zone | creates the bucket and limits what a sender may do | adds the data sources that may send files |
| Environments | switches dev, stage and prod on for the team | chooses where each schema and volume is created |
| The template | maintains the workflows and the Terraform code | reviews its own YAML |

The split follows one rule: the team owns the things that need knowledge of the team's
data, and Dataspeilet owns the things that have to be the same and safe for every team.

## The YAML is the source

For schemas and volumes, the files are the only source of access. What is in the files is
what exists. Access that someone gives by hand in Databricks, and that is not in the files,
is removed at the next deploy.

This can feel strict, but the alternative is two sources that slowly disagree. If access can
come from both the files and from clicks in Databricks, then the files no longer answer the
question "who can read this schema?". One source keeps the answer correct and consistent.

Group members work a little differently. The config repo manages only the memberships that
are written in its files. A person who was added to a group by hand is not removed.

## Groups today, and where they are going

Databricks has two kinds of groups. Account groups belong to the whole Databricks account
and can be filled from Entra ID. Workspace-local groups exist in one workspace only.

The goal for the platform is that groups and their members come from Entra ID, as described
in [Roles and permissions](../../referanse/roller-og-rettigheter.md). That is not in place
for every workspace yet, because setting up a new group and its members in Entra ID takes
time.

Until then, the team's three groups are workspace-local groups that Dataspeilet creates, and
the team chooses the members in the config repo. This gives a team a working setup from the
first day. When a workspace moves to groups from Entra ID, the members are managed there,
and this part of the config repo is expected to go away.

## Two identities, and no stored secrets

GitHub Actions does the work, and it uses two service principals. A service principal is an
identity for a program, not for a person.

- The **pull request service principal** makes the plan. A pull request contains changes
  that nobody has reviewed yet, so this identity has no rights on the team's catalogs. It
  cannot read or change the team's data.
- The **deploy service principal** makes the changes, and it runs after a merge.

Two identities mean that unreviewed code never runs with the rights to change anything.
That is the reason for the split.

Neither identity has a password or a key that is stored somewhere. For each run, GitHub
Actions gets a token that is valid for a short time (GitHub OIDC). There is no secret in
the repository that can leak or that has to be rotated.

## Deleting is a second, deliberate step

Removing a schema or a volume from the files means deleting it. A deleted volume loses its
files. Because one removed line can cost data, a delete is never part of a normal deploy:

- If a merge would delete a schema or a volume, the deploy stops with an error.
- Someone in the team then starts the deploy again by hand and ticks a box that allows the
  delete.
- A schema that still has tables or volumes is not deleted even then. The deploy fails
  instead.

The extra step is there to make a delete a decision, not an accident.

## The limits are set outside the repository

A config repo cannot give itself more rights. What its two service principals may do is
decided by Dataspeilet, outside the repository:

- The deploy service principal can create schemas only in the team's own catalogs.
- A data source gets a role that can only reach the team's landing zone. Dataspeilet sets
  this limit outside the repository, so no change in the repository can widen it.

So a mistake in the files, or a careless review, stays inside the team's own area. This is
what makes it safe to let a team approve its own changes.

## Trade-offs and limitations

- **A pull request is slower than a click.** For one small change, a few clicks in
  Databricks are faster. The pull request pays off when the question later is who changed
  what, and why.
- **The plan on a pull request is not the full truth.** It compares the files with the
  result of the last deploy, and does not look at Databricks itself. A change that someone
  made by hand in Databricks is not visible in the plan. The deploy after the merge checks
  the real state before it changes anything.
- **Only the team's three groups.** A team cannot create its own groups in the config repo
  yet, and only people, by email, can be members. Creating your own groups is planned for a
  later version.
- **Structure and access only.** Tables, jobs and pipelines are not created here. They
  belong to the team's code, see [Declarative Automation Bundles](databricks-bundles.md).

## Related content

- [Create a schema and give access](../../guider/selvbetjening/opprette-skjema-og-gi-tilgang.md)
- [Create a volume](../../guider/selvbetjening/opprette-volum.md)
- [Manage group members](../../guider/selvbetjening/administrere-gruppemedlemmer.md)
- [Add a data source](../../guider/selvbetjening/legge-til-datakilde.md)
- [Take stage and prod into use](../../guider/selvbetjening/ta-i-bruk-stage-og-prod.md)
- [Read the plan on a pull request](../../guider/selvbetjening/lese-pull-request-planen.md)
- [Selvbetjening config repo reference](../../referanse/selvbetjening-config-repo.md): the files, fields, privileges and
  checks
- [Roles and access control](roller-og-tilgangsstyring.md): why access follows roles and
  groups
- [Classification of sensitivity](klassifisering-sensitivitet.md): what green, yellow and
  red mean
- [Roles and permissions](../../referanse/roller-og-rettigheter.md): what each role can do
- [Landing zone](../../referanse/landing-zone.md): where data sources send their files
