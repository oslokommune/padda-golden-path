---
title: Selvbetjent konfigurasjon
description: Filene i et teams config-repo, feltene i dem, de tillatte rettighetene, sjekkene på en pull request og tegnene i plankommentaren.
diataxis: reference
---

# Selvbetjent konfigurasjon

Denne siden lister opp filene et team redigerer i config-repoet sitt, feltene i hver fil,
og sjekkene som kjøres på dem. Hvorfor det fungerer slik, er forklart i
[Selvbetjent konfigurasjon](../om-plattformen/konsepter/selvbetjening-config-repo.md).
Stegene for hver oppgave finner du i veiledningene under «Selvbetjening». Start med
[Lese planen på en pull request](../guider/selvbetjening/lese-pull-request-planen.md).

## Filer

Teamet redigerer bare filene i `workspace/`.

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

| Fil | Inneholder | Delt etter |
|---|---|---|
| `workspace/<farge>/schemas.yml` | skjemaer og hvem som har tilgang til dem | `environments` på hvert skjema |
| `workspace/<farge>/volumes.yml` | volumer og hvem som har tilgang til dem | `environments` på hvert volum |
| `workspace/groups.yml` | medlemmene i teamets grupper | én blokk per miljø |
| `workspace/data_sources.yml` | de eksterne systemene som kan sende filer til landing zonen | én blokk per miljø |

En mappe i `workspace/` kan bare hete `green`, `yellow` eller `red`, og den kan bare
inneholde `schemas.yml` og `volumes.yml`.

Alt utenfor `workspace/` kommer fra malen og må godkjennes av Dataspeilet: `.github/`,
`services/`, `package-config.yml` og `packages.yml`.

## Kataloger

Hver fargemappe hører til én katalog. Dataspeilet oppretter katalogene.

| Mappe | Katalog | Ment for |
|---|---|---|
| `workspace/green` | `<prefiks>_<miljø>_green` | åpne data |
| `workspace/yellow` | `<prefiks>_<miljø>_yellow` | interne data |
| `workspace/red` | `<prefiks>_<miljø>_red` | sensitive data eller personopplysninger |

## `schemas.yml`

```yaml
schemas:
  barnehage:
    environments: [dev]
    comment: Data om barnehager.
    grants:
      - principal: mitt-team_DATAANALYTIKERE
        privileges: [USE_SCHEMA, SELECT]
      - principal: fornavn.etternavn@oslo.kommune.no
        privileges: [USE_SCHEMA, SELECT, MODIFY]
```

| Felt | Påkrevd | Verdi |
|---|---|---|
| navn (nøkkelen) | ja | små bokstaver, tall og `_`, starter med en bokstav, høyst 63 tegn |
| `environments` | ja | en liste med en eller flere av `dev`, `stage`, `prod`. `[]` betyr at skjemaet ikke opprettes noe sted |
| `comment` | nei | tekst som vises på skjemaet i Databricks |
| `grants` | nei | en liste med `principal` og `privileges`, se [Tilganger](#tilganger) |

Et nytt config-repo kommer med skjemaene `bronze`, `silver` og `gold` i hver farge, alle
med `environments: []`. Ingen av dem opprettes før teamet legger til et miljø.

For stegene, se
[Opprette et skjema og gi tilgang](../guider/selvbetjening/opprette-skjema-og-gi-tilgang.md).
For å opprette et skjema i flere miljøer, se
[Ta i bruk stage og prod](../guider/selvbetjening/ta-i-bruk-stage-og-prod.md).

## `volumes.yml`

Volumer står under skjemaet de hører til.

```yaml
volumes:
  bronze:
    files:
      environments: [dev]
      comment: Råfiler.
      grants:
        - principal: mitt-team_DATAANSVARLIGE
          privileges: [READ_VOLUME, WRITE_VOLUME]
```

| Felt | Påkrevd | Verdi |
|---|---|---|
| skjema (den første nøkkelen) | ja | et skjema i `schemas.yml` i samme mappe |
| navn (den andre nøkkelen) | ja | samme regel som et skjemanavn. Unikt i skjemaet |
| `environments` | ja | en liste med en eller flere av `dev`, `stage`, `prod`. Bare miljøer som skjemaet også har |
| `comment` | nei | tekst som vises på volumet i Databricks |
| `grants` | nei | en liste med `principal` og `privileges`, se [Tilganger](#tilganger) |

Et volum er et administrert volum (managed volume): Databricks lagrer filene i den
administrerte lagringen til skjemaet, se
[What are Unity Catalog volumes?](https://docs.databricks.com/aws/en/volumes/).
Stien er `/Volumes/<katalog>/<skjema>/<navn>/`.

For stegene, se [Opprette et volum](../guider/selvbetjening/opprette-volum.md).

## Tilganger

En tilgang (`grants`) har to felt.

| Felt | Verdi |
|---|---|
| `principal` | en av teamets grupper, e-postadressen til en person, eller applikasjons-ID-en til en service principal |
| `privileges` | en liste med rettigheter fra tabellene under |

En tilgang til en gruppe gis til hver person som står under den gruppen i `groups.yml`. En
person som får rettigheter fra flere tilganger på samme skjema eller volum, får alle.

!!! note "Filen inneholder alle tilgangene"
    Tilgangene i filen er alle tilgangene på det skjemaet eller volumet. En tilgang som er
    gitt for hånd i Databricks, blir fjernet ved neste deploy.

### Rettigheter på et skjema

| Rettighet | Lar principalen |
|---|---|
| `USE_SCHEMA` | se skjemaet. Trengs for alt annet |
| `SELECT` | lese tabeller |
| `MODIFY` | legge til, endre og slette data i tabeller |
| `CREATE_TABLE` | opprette tabeller |
| `CREATE_VOLUME` | opprette volumer |
| `READ_VOLUME` | lese filer i volumene i skjemaet |
| `WRITE_VOLUME` | legge til, endre og slette filer i volumene i skjemaet |

Også tillatt: `CREATE_FUNCTION`, `CREATE_MODEL`, `CREATE_MATERIALIZED_VIEW`, `EXECUTE`,
`REFRESH` og `APPLY_TAG`. Alle andre rettigheter, for eksempel `ALL_PRIVILEGES` eller
`MANAGE`, gjør at pull requesten feiler. Hva hver rettighet tillater, er beskrevet i
[Unity Catalog privileges reference](https://docs.databricks.com/aws/en/data-governance/unity-catalog/manage-privileges/privileges)
fra Databricks.

### Rettigheter på et volum

| Rettighet | Lar principalen |
|---|---|
| `READ_VOLUME` | lese filer |
| `WRITE_VOLUME` | legge til, endre og slette filer |
| `APPLY_TAG` | sette tagger på volumet |

Principalen trenger også `USE_SCHEMA` på skjemaet til volumet, se
[READ VOLUME](https://docs.databricks.com/aws/en/data-governance/unity-catalog/manage-privileges/privileges#read-volume)
i referansen fra Databricks.

## `groups.yml`

```yaml
environments:
  dev:
    mitt-team_WORKSPACE_ADMINS: []
    mitt-team_DATAANALYTIKERE:
      - fornavn.etternavn@oslo.kommune.no
    mitt-team_DATAANSVARLIGE: []
```

| Felt | Verdi |
|---|---|
| miljø | `dev`, `stage` eller `prod` |
| gruppe | en av teamets tre grupper: `<team>_WORKSPACE_ADMINS`, `<team>_DATAANALYTIKERE`, `<team>_DATAANSVARLIGE` |
| medlemmer | en liste med e-postadresser. `[]` for ingen medlemmer |

- Et medlem må være en bruker som finnes i Databricks-kontoen. Service principals og andre
  grupper kan ikke være medlemmer.
- En person som står i en gruppe, blir også lagt til i workspacet.
- En person som fjernes fra alle gruppene, mister tilgangen til workspacet.
- En person som er lagt til i en gruppe for hånd i Databricks, blir ikke fjernet.
- Å være medlem av `<team>_WORKSPACE_ADMINS` gjør ikke en person til
  workspace-administrator.

For stegene, se
[Administrere gruppemedlemmer](../guider/selvbetjening/administrere-gruppemedlemmer.md).

## `data_sources.yml`

```yaml
environments:
  dev:
    booking:
      trusted_principal_arns:
        - arn:aws:iam::123456789012:root
      confidentiality: [green]
```

| Felt | Påkrevd | Verdi |
|---|---|---|
| miljø | ja | `dev`, `stage` eller `prod`. `{}` for ingen datakilder |
| navn (nøkkelen) | ja | små bokstaver, tall og `-`, høyst 31 tegn |
| `trusted_principal_arns` | ja | en liste med IAM-ARN-er: AWS-kontoene eller rollene til systemet som sender |
| `confidentiality` | nei | en liste med en eller flere av `green`, `yellow`, `red`. Standard er alle tre |

Hver datakilde får en IAM-rolle som heter `<workspace>-<navn>-ingest`. Rollen kan liste,
lese, skrive og slette filer under `<navn>/<confidentiality>/` i landing zone-bøtta, se
[Landing zone](landing-zone.md).

En datakilde kan bare ha de to feltene `trusted_principal_arns` og `confidentiality`. Et
felt med et annet navn, for eksempel en feilstavet `confidentiality`, gjør at pull
requesten feiler. Uten denne sjekken ville det feilstavede feltet blitt ignorert, og
datakilden ville fått standardverdien: alle tre fargene.

For stegene, se [Legge til en datakilde](../guider/selvbetjening/legge-til-datakilde.md).

## Sjekker

| Når | Hva som sjekkes |
|---|---|
| `make check` på din egen maskin | YAML-filene er gyldige, mappene og filene i `workspace/` er de tillatte, og `groups.yml` har kjente miljøer og lister med medlemmer |
| Pull request | de samme sjekkene, og en Terraform-plan for hvert miljø med reglene for navn, miljøer, principaler og rettigheter |
| Deploy etter merge | at hver e-postadresse finnes i Databricks, og at ingen skjemaer eller volumer slettes uten `allow_delete` |

`make check` trenger ingen innlogging, men disse verktøyene må være installert:

- [`uv`](https://docs.astral.sh/uv/)
- [`yq`](https://github.com/mikefarah/yq), versjon 4. Det finnes flere verktøy som heter
  `yq`. Dette er det som er laget av Mike Farah; de andre har en annen syntaks.
- [`terraform`](https://developer.hashicorp.com/terraform/install)

En e-postadresse som ikke finnes i Databricks, kommer gjennom pull requesten. Deployen
feiler på den, og ingen blir opprettet eller invitert.

## Plankommentaren

En pull request får én kommentar per miljø, med tittelen `Plan: <miljø>`. Den oppdateres
ved hver push.

| Statuslinje | Betyr |
|---|---|
| 🟩 Terraform plan succeeded: No changes | ingenting endres i dette miljøet |
| 🟧 Terraform plan succeeded: 2 to add, 1 to change, 0 to destroy. | noe endres. Tabellen under linjen sier hva |
| ❌ Terraform plan failed | en sjekk feilet. Meldingen står under «Show error» |

Tallene teller Terraform-ressurser, ikke linjer i tabellen. Alle tilgangene på ett skjema
er én ressurs.

| Tegn | Betyr |
|---|---|
| ➕ | noe nytt: et skjema, et volum, tilgang til workspacet, en datakilde |
| 🔑 | en principal får tilgang |
| 🔒 | en principal mister tilgang |
| ✏️ | noe endres, for eksempel rettigheter eller en kommentar |
| 👤 | en person legges til i en gruppe |
| ➖ | en person fjernes fra en gruppe |
| ⚠️ | et skjema, et volum eller en datakilde slettes, eller en person mister tilgang til workspacet |

Når et skjema eller et volum vil bli slettet, starter kommentaren med en varselboks som
lister dem opp.

Hvordan du ser over en endring med kommentaren, står i
[Lese planen på en pull request](../guider/selvbetjening/lese-pull-request-planen.md).

## Arbeidsflyten Deploy

| Utløser | Hva den gjør |
|---|---|
| Pull request | lager planen og skriver plankommentaren. Endrer ingenting |
| Merge til `main` | lager en ny plan og utfører den, én gang per miljø |
| Kjørt for hånd på `main` | det samme som en merge. Med `allow_delete` krysset av sletter den også skjemaer og volumer |

## Relatert innhold

- [Selvbetjent konfigurasjon](../om-plattformen/konsepter/selvbetjening-config-repo.md):
  hvorfor det fungerer slik
- [Opprette et skjema og gi tilgang](../guider/selvbetjening/opprette-skjema-og-gi-tilgang.md)
- [Roller og rettigheter](roller-og-rettigheter.md): hva hver rolle kan gjøre
- [Landing zone](landing-zone.md): bøtta som datakildene sender til
