---
title: Opprette et skjema og gi tilgang
description: Hvordan du legger til et skjema i config-repoet, gir en gruppe eller en person tilgang til det, og sletter det igjen.
diataxis: how-to
---

# Opprette et skjema og gi tilgang

Denne veiledningen viser hvordan du legger til et skjema i teamets config-repo, gir tilgang
til det, og sletter det.

## Opprette et skjema

1. Velg fargen som passer til dataene: `green`, `yellow` eller `red`. Se
   [Klassifisering av sensitivitet](../../om-plattformen/konsepter/klassifisering-sensitivitet.md).
2. Åpne `workspace/<farge>/schemas.yml` på en ny branch, og legg til skjemaet under
   `schemas:`.

    ```yaml
    schemas:
      barnehage:
        environments: [dev]
        comment: Data om barnehager.
    ```

    - Navnet, her `barnehage`: små bokstaver, tall og `_`, og det må starte med en bokstav.
    - `environments` sier hvor skjemaet opprettes: `dev`, `stage`, `prod`. Feltet er
      påkrevd. `[]` betyr at skjemaet ikke opprettes noe sted.
    - `comment` sier hva skjemaet er til. Teksten vises i Databricks.

    For å slå på et av skjemaene som et nytt config-repo kommer med (`bronze`, `silver`,
    `gold`), endrer du `environments: []` til `environments: [dev]`.

3. Åpne en pull request. Plankommentaren viser ➕ `New schema`. Se
   [Lese planen på en pull request](lese-pull-request-planen.md).
4. Få en i teamet til å se over, og merge. Skjemaet finnes når Deploy-kjøringen er grønn.

## Gi tilgang

1. Legg til en tilgang på skjemaet: hvem (`principal`) og hva de kan gjøre (`privileges`).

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

2. Velg principal.

    | Principal | Bruk den til |
    |---|---|
    | En av teamets grupper | det meste av tilgang: folk kommer og går, gruppen består |
    | En e-postadresse | én person som ikke er med i en gruppe |
    | En applikasjons-ID | en service principal, for eksempel for en jobb |

3. Velg rettigheter. For å lese tabeller trengs `USE_SCHEMA` og `SELECT`. Alle
   rettighetene, og hva de tillater, står i
   [referansen](../../referanse/selvbetjening-config-repo.md#rettigheter-pa-et-skjema).

4. Åpne en pull request. Plankommentaren har én 🔑-linje per person som får tilgang. En
   tilgang til en gruppe gir én linje per medlem av gruppen.
5. Få en i teamet til å se over, og merge.

For å ta bort tilgang fjerner du tilgangen, eller rettigheten, og merger. Plankommentaren
viser 🔒.

!!! warning "Tilgang som er gitt for hånd, blir fjernet"
    Tilgangene i filen er alle tilgangene på skjemaet. Tilgang som noen har gitt for hånd i
    Databricks, blir fjernet ved neste deploy. Legg den inn i filen for å beholde den.

## Slette et skjema

1. Slett eller flytt tabellene og volumene i skjemaet. Et skjema som fortsatt har innhold,
   blir ikke slettet.
2. Fjern skjemaet fra `schemas.yml`, eller sett `environments: []` for å beholde
   definisjonen. Fjern volumene til skjemaet fra `volumes.yml` i samme pull request.
3. Åpne en pull request. Plankommentaren starter med en varselboks som nevner skjemaet.
4. Merge. Deploy-kjøringen stopper på «Check for deletes», og ingenting blir endret.
5. I GitHub, gå til **Actions**, så **Deploy**, så **Run workflow**. Velg branchen `main`,
   kryss av i boksen **allow_delete**, og kjør.

    ![Menyen Run workflow på Deploy-siden, med branchen main og boksen allow_delete](../images/config-repo-allow-delete.png)

Hvis varselboksen nevner et skjema du ikke mente å slette, legger du det tilbake i filen før
du merger.

## Feilsøking

??? failure "`Schema and volume names: lowercase letters, digits and ...`"

    Navnet bryter regelen: små bokstaver, tall og `_`, og det må starte med en bokstav. Gi
    skjemaet et nytt navn, for eksempel `Barnehage-2026` til `barnehage_2026`.

??? failure "`environments can only be dev, stage and prod ([] = off).`"

    Bruk bare `dev`, `stage` og `prod` i `environments`.

??? failure "`A grant's principal must be an email, a service principal application ID or one of the team's groups`"

    Sjekk at gruppenavnet er skrevet likt som i `workspace/groups.yml`.

??? failure "`Schema privileges can only be: ...`"

    Bruk en rettighet fra
    [listen](../../referanse/selvbetjening-config-repo.md#rettigheter-pa-et-skjema).

??? failure "Deployen feiler med «Could not find principal»"

    E-postadressen finnes ikke i Databricks. Rett den i en ny pull request.

??? failure "Deployen med `allow_delete` feiler"

    Skjemaet har fortsatt tabeller eller volumer. Slett dem og kjør deployen på nytt.

## Relatert innhold

- [Opprette et volum](opprette-volum.md)
- [Administrere gruppemedlemmer](administrere-gruppemedlemmer.md)
- [Selvbetjent konfigurasjon](../../referanse/selvbetjening-config-repo.md#schemasyml):
  feltene i `schemas.yml` og alle rettighetene
- [Selvbetjent konfigurasjon](../../om-plattformen/konsepter/selvbetjening-config-repo.md):
  hvorfor det fungerer slik
