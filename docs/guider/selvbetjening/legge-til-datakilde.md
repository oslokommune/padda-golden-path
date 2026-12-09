---
title: Add a data source
description: How to let an outside system send files to the team's landing zone by adding a data source in the config repo, and how to remove it again.
diataxis: how-to
icon: lucide/construction
---

# Add a data source

This guide shows how to let an outside system send files to your team's landing zone. You
add the system as a data source in the config repo. It then gets its own IAM role in AWS,
which it uses to upload files.

!!! note "Only for systems with their own AWS account"
    A data source in the config repo logs in from its own AWS account. For a system
    without an AWS account, ask Dataspeilet for a sender with access keys, see
    [Upload files to the landing zone](../hente-inn-data/laste-opp-til-landing-zone.md).

## Before you begin

Ask the owners of the sending system for their AWS account ID, or for the ARN of the role
that will send the files.

## Add the data source

1. On a new branch, open `workspace/data_sources.yml`.
2. Add the data source under the environment.

    ```yaml
    environments:
      dev:
        booking:
          trusted_principal_arns:
            - arn:aws:iam::123456789012:root
          confidentiality: [green]
    ```

    - The name, here `booking`, becomes part of the role name and the folder in the bucket.
      Use lowercase letters, digits and `-`, at most 31 characters.
    - `trusted_principal_arns` lists who may use the role: the AWS account of the sending
      system, or one role in that account.
    - `confidentiality` says which folders the source may write to. Leave it out to allow
      `green`, `yellow` and `red`.

3. Open a pull request. The plan comment shows `➕ New data source`.
4. Review `trusted_principal_arns` with care, and merge.

    !!! warning "Whoever is listed can write to the landing zone"
        Check the account ID in `trusted_principal_arns` to be sure it is the correct one.

5. Ask Dataspeilet in
   [#dig-dataspeilet-support](https://oslokommune.slack.com/archives/C01DE13PLDP) for the
   role ARN and the external ID of the data source. The external ID is a secret, and
   Dataspeilet shares it through 1Password.
6. Send the role ARN to the owners of the sending system. They need the role ARN and the
   external ID to log in as the role from their own AWS account. How they set that up and
   upload a file is described in
   [Upload files to the landing zone](../hente-inn-data/laste-opp-til-landing-zone.md#laste-opp-med-iam-rolle-anbefalt).

The system can then write to `s3://<landing zone bucket>/booking/green/`.

## Remove a data source

1. Remove the data source from `workspace/data_sources.yml`.
2. Open a pull request. The plan comment shows `⚠️ Data source ... removed`.
3. Get a review, and merge.

The role and its external ID are deleted, and the system can no longer send files. Files
that are already in the landing zone stay there. They are not deleted automatically, see
[Landing zone](../../referanse/landing-zone.md#sletting-og-oppbevaring). Lifecycle rules
that delete old files per data source are planned for a later version of the config repo.

## Troubleshooting

| What you see | Do this |
|---|---|
| `Source names in workspace/data_sources.yml: lowercase letters, digits and "-", max 31 characters.` | rename the data source |
| `trusted_principal_arns in workspace/data_sources.yml must be IAM ARNs` | write the full ARN, for example `arn:aws:iam::123456789012:root` |
| `Unknown key(s) in workspace/data_sources.yml` | use only `trusted_principal_arns` and `confidentiality` |

## Related content

- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#data_sourcesyml): the fields of
  `data_sources.yml`
- [Landing zone](../../referanse/landing-zone.md): the bucket, the folders and the roles
- [Set up Auto Loader](../hente-inn-data/auto-loader.md): read the files into bronze
- [Selvbetjening config repo](../../om-plattformen/konsepter/selvbetjening-config-repo.md): who owns what
