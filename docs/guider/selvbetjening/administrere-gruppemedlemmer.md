---
title: Administrere gruppemedlemmer
description: Hvordan du legger til og fjerner personer i teamets grupper i config-repoet, og slik gir eller tar bort tilgang til workspacet og dataene.
diataxis: how-to
---

# Administrere gruppemedlemmer

Denne veiledningen viser hvordan du legger til en person i en av teamets grupper, og
hvordan du fjerner personen, i config-repoet. Gruppene er lokale grupper i teamets
Databricks-workspace, og Dataspeilet oppretter dem. Et medlem av en gruppe kan åpne
workspacet og får alle tilgangene som er gitt til gruppen i `schemas.yml` og `volumes.yml`.

## Før du begynner

Personen må finnes som bruker i Databricks. Brukere kommer fra Entra ID, se
[Slik får du tilgang](../../kom-i-gang/slik-faar-du-tilgang.md).

## Legge til en person

1. Åpne `workspace/groups.yml` på en ny branch.
2. Legg til e-postadressen under gruppen, i riktig miljø.

    ```yaml
    environments:
      dev:
        mitt-team_WORKSPACE_ADMINS: []
        mitt-team_DATAANALYTIKERE:
          - kari.nordmann@oslo.kommune.no
          - ola.nordmann@oslo.kommune.no
        mitt-team_DATAANSVARLIGE: []
    ```

    En gruppe uten medlemmer skrives som `[]`.

3. Åpne en pull request, og sjekk plankommentaren. For en ny person viser den:
    - 👤 personen legges til i gruppen
    - ➕ personen får tilgang til workspacet, hvis personen ikke hadde det fra før
    - 🔑 én linje for hvert skjema og volum gruppen har tilgang til
4. Få en i teamet til å se over, og merge.

## Fjerne en person

1. Fjern e-postadressen fra gruppen i `workspace/groups.yml`.
2. Åpne en pull request, og sjekk plankommentaren. Den viser ➖ for gruppen og 🔒 for
   tilgangen personen mister.
3. Få en i teamet til å se over, og merge.

!!! warning "Fjernet fra alle grupper betyr ingen tilgang til workspacet"
    En person som ikke lenger er med i noen av gruppene, mister tilgangen til workspacet.
    Plankommentaren viser da ⚠️ `... loses access to the workspace`.

## Feilsøking

??? failure "`members must be a list (use [] for none)`"

    Skriv `[]` etter en gruppe som ikke har medlemmer.

??? failure "`unknown environment(s)`"

    Bruk `dev`, `stage` eller `prod`.

??? failure "Deployen feiler med «Principal not found in account»"

    E-postadressen finnes ikke i Databricks. Ingen ble opprettet eller invitert. Rett
    e-postadressen i en ny pull request.

??? failure "En person er med i gruppen i Databricks, men står ikke i `groups.yml`"

    Personen er lagt til for hånd i Databricks. Config-repoet fjerner bare de medlemmene det
    selv har lagt til. En workspace-administrator må fjerne personen i Databricks.

## Relatert innhold

- [Opprette et skjema og gi tilgang](opprette-skjema-og-gi-tilgang.md): gi en gruppe
  tilgang til data
- [Selvbetjent konfigurasjon](../../om-plattformen/konsepter/selvbetjening-config-repo.md#grupper-i-dag-og-veien-videre):
  hvorfor gruppene fungerer slik
- [Selvbetjent konfigurasjon](../../referanse/selvbetjening-config-repo.md#groupsyml):
  reglene for `groups.yml`
- [Roller og rettigheter](../../referanse/roller-og-rettigheter.md)
