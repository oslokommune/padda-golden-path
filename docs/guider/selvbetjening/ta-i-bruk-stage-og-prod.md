---
title: Ta i bruk stage og prod
description: Hvordan du oppretter et skjema eller et volum i stage og prod fra config-repoet, og hvordan du setter gruppemedlemmer og datakilder der.
diataxis: how-to
icon: lucide/construction
---

# Ta i bruk stage og prod

Denne veiledningen viser hvordan du velger hvilke miljøer et skjema eller et volum
opprettes i: dev, stage eller prod. Du gjør det fra teamets config-repo. Hvert miljø er sitt
eget workspace, og de samme filene beskriver alle.

## Før du begynner

Dataspeilet må slå på miljøet for config-repoet ditt. En pull request får da en
plankommentar for det miljøet, for eksempel `Plan: prod`. Hvis du ikke får den kommentaren,
spør i
[#dig-dataspeilet-support](https://oslokommune.slack.com/archives/C01DE13PLDP).

## Legge et skjema i et annet miljø

1. Åpne `workspace/<farge>/schemas.yml` på en ny branch, og legg til miljøet i listen på
   skjemaet.

    ```yaml
    schemas:
      sales:
        environments: [dev, prod]
    ```

2. Gjør det samme for volumene til skjemaet i `workspace/<farge>/volumes.yml`. Et volum
   kan bare være i miljøer der skjemaet er.
3. Åpne en pull request. Les plankommentaren for det nye miljøet: den viser
   `➕ New schema`, og kommentaren for dev viser «No changes».
4. Få en i teamet til å se over, og merge. Hvert miljø deployes for seg.

Tilgangene på skjemaet er de samme i alle miljøer. En tilgang til en gruppe gir tilgang til
medlemmene av gruppen i det miljøet.

## Sette medlemmer og datakilder for miljøet

Gruppemedlemmer og datakilder skrives per miljø, fordi de er forskjellige i dev og prod.

1. Fyll inn gruppene under det nye miljøet i `workspace/groups.yml`. Se
   [Administrere gruppemedlemmer](administrere-gruppemedlemmer.md).

    ```yaml
    environments:
      dev:
        mitt-team_DATAANALYTIKERE:
          - jane.doe@oslo.kommune.no
      prod:
        mitt-team_DATAANALYTIKERE:
          - john.doe@oslo.kommune.no
    ```

2. Legg til datakildene under det nye miljøet i `workspace/data_sources.yml`. Se
   [Legge til en datakilde](legge-til-datakilde.md).

## Ta et skjema ut av et miljø

Å fjerne et miljø fra listen sletter skjemaet der. Følg
[Slette et skjema](opprette-skjema-og-gi-tilgang.md#slette-et-skjema).

## Feilsøking

| Det du ser | Gjør dette |
|---|---|
| Ingen plankommentar for miljøet | Dataspeilet har ikke slått på miljøet for config-repoet ditt. Spør i [#dig-dataspeilet-support](https://oslokommune.slack.com/archives/C01DE13PLDP) |
| `environments can only be dev, stage and prod ([] = off).` | bruk bare `dev`, `stage` og `prod` i listen |
| `A volume's environments must also be in its schema's environments` | legg til miljøet på skjemaet også, eller fjern det fra volumet |
| Planen for det nye miljøet gir ingen tilgang | gruppene har ingen medlemmer i det miljøet. Fyll inn `workspace/groups.yml` |

## Relatert innhold

- [Lese planen på en pull request](lese-pull-request-planen.md)
- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md): alle filer og
  felt
- [Deploye til produksjon med GitHub Actions](../utvikle-og-deploye/deploye-til-produksjon.md):
  teamets kode, ikke oppsettet
