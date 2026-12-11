---
title: Opprette et volum
description: Hvordan du legger til et volum for filer i et skjema i config-repoet, gir tilgang til det, og sletter det igjen.
diataxis: how-to
icon: lucide/construction
---

# Opprette et volum

Denne veiledningen viser hvordan du legger til et volum, en mappe for filer i et skjema, i
teamets config-repo.

Et volum er til teamets egne filer. Filer fra et eksternt system kommer inn i landing
zonen, se [Legge til en datakilde](legge-til-datakilde.md).

## Før du begynner

Skjemaet må stå i `workspace/<farge>/schemas.yml`, i de miljøene der du vil ha volumet. Se
[Opprette et skjema og gi tilgang](opprette-skjema-og-gi-tilgang.md).

## Opprette volumet

1. Åpne `workspace/<farge>/volumes.yml` på en ny branch. Legg til volumet under `volumes:`,
   og deretter under skjemaet det hører til.

    ```yaml
    volumes:
      silver:
        exports:
          environments: [dev]
          comment: Filer for silver-steget.
          grants:
            - principal: mitt-team_DATAANSVARLIGE
              privileges: [READ_VOLUME, WRITE_VOLUME]
    ```

    - `silver` er skjemaet, og `exports` er navnet på volumet. Navnet følger samme regel
      som et skjemanavn, og det må være unikt i skjemaet.
    - `environments` sier hvor volumet opprettes. Bruk bare miljøer som skjemaet også er i.
    - `comment` sier hva volumet er til. Teksten vises i Databricks.

2. Velg rettigheter: `READ_VOLUME` for å lese filer, `WRITE_VOLUME` for å legge til, endre
   og slette filer.
3. Sjekk at hver principal også har `USE_SCHEMA` på skjemaet, i `schemas.yml`.
4. Åpne en pull request. Plankommentaren viser `➕ New volume`.
5. Få en i teamet til å se over, og merge.

Filene ligger da i `/Volumes/<katalog>/<skjema>/<volum>/`, for eksempel
`/Volumes/mitt_team_dev_green/silver/exports/`.

## Slette et volum

!!! warning "Filene slettes sammen med volumet"
    Et volum blir slettet også når det ligger filer i det. Kopier det du trenger først.

1. Fjern volumet fra `volumes.yml`, eller sett `environments: []` for å beholde
   definisjonen.
2. Åpne en pull request. Plankommentaren starter med en varselboks som nevner volumet.
3. Merge. Deploy-kjøringen stopper på «Check for deletes», og ingenting blir endret.
4. I GitHub, gå til **Actions**, så **Deploy**, så **Run workflow**. Velg branchen `main`,
   kryss av i boksen **allow_delete**, og kjør. Menyen er vist i
   [Slette et skjema](opprette-skjema-og-gi-tilgang.md#slette-et-skjema).

## Feilsøking

| Det du ser | Gjør dette |
|---|---|
| `Each schema the volumes are listed under must be in the same catalog's schemas.` | legg til skjemaet i `schemas.yml` i samme fargemappe, eller rett navnet |
| `A volume's environments must also be in its schema's environments` | legg til miljøet på skjemaet, eller fjern det fra volumet |
| `Volume privileges can only be: READ_VOLUME, WRITE_VOLUME, APPLY_TAG.` | flytt tabellrettigheter som `SELECT` til skjemaet i `schemas.yml` |

## Relatert innhold

- [Opprette et skjema og gi tilgang](opprette-skjema-og-gi-tilgang.md)
- [Lese planen på en pull request](lese-pull-request-planen.md)
- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#volumesyml):
  feltene i `volumes.yml` og rettighetene
