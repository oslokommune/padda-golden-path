---
title: Ta i bruk stage og prod
description: Hvordan du oppretter et skjema eller et volum i stage og prod fra config-repoet, og hvordan du setter gruppemedlemmer og datakilder der.
diataxis: how-to
---

# Ta i bruk stage og prod

Denne veiledningen viser hvordan du velger hvilke miljøer et skjema eller et volum
opprettes i: `dev`, `stage` eller `prod`. Du gjør det fra teamets config-repo. Hvert miljø er sitt
eget workspace, og de samme filene beskriver alle.

## Før du begynner

Miljøet må være slått på for config-repoet ditt før du kan bruke det. Det er Dataspeilet
som slår det på. Du kan ikke gjøre det selv.

1. Sjekk om miljøet er slått på. Åpne en pull request i config-repoet, hvilken som helst,
   og se etter en plankommentar for miljøet, for eksempel `Plan: prod`.
2. Finnes kommentaren, er miljøet slått på. Gå videre til neste avsnitt.
3. Mangler kommentaren, be Dataspeilet om å slå på miljøet. Skriv i
   [#dig-databricks-brukerforum](https://oslokommune.slack.com/archives/C0CJUDQ5W3T) og oppgi:
    - navnet på config-repoet
    - hvilket miljø det gjelder: `dev`, `stage` eller `prod`
    - navnet på workspacet for det miljøet
4. Vent til Dataspeilet sier fra at det er gjort. Sjekk deretter på nytt som i steg 1.

!!! note "Teamet må ha et workspace for miljøet"
    Hvert miljø er sitt eget workspace. Det gjelder både `dev`, `stage` og `prod`. Har ikke
    teamet et workspace for miljøet ennå, må det opprettes først. Be Dataspeilet om det i
    [#dig-databricks-brukerforum](https://oslokommune.slack.com/archives/C0CJUDQ5W3T).

## Legge et skjema i et annet miljø

1. Åpne `workspace/<farge>/schemas.yml` på en ny branch, og legg til miljøet i listen på
   skjemaet.

    ```yaml
    schemas:
      barnehage:
        environments: [dev, prod]
    ```

2. Gjør det samme for volumene til skjemaet i `workspace/<farge>/volumes.yml`. Et volum
   kan bare være i miljøer der skjemaet er.
3. Åpne en pull request. Les plankommentaren for det nye miljøet: den viser
   ➕ `New schema`, og kommentaren for `dev` viser «No changes».
4. Få en i teamet til å se over, og merge. Hvert miljø deployes for seg.

Tilgangene på skjemaet er de samme i alle miljøer. En tilgang til en gruppe gir tilgang til
medlemmene av gruppen i det miljøet.

## Sette medlemmer og datakilder for miljøet

Gruppemedlemmer og datakilder skrives per miljø, fordi de er forskjellige i `dev` og `prod`.

1. Fyll inn gruppene under det nye miljøet i `workspace/groups.yml`. Se
   [Administrere gruppemedlemmer](administrere-gruppemedlemmer.md).

    ```yaml
    environments:
      dev:
        mitt-team_DATAANALYTIKERE:
          - kari.nordmann@oslo.kommune.no
      prod:
        mitt-team_DATAANALYTIKERE:
          - ola.nordmann@oslo.kommune.no
    ```

2. Legg til datakildene under det nye miljøet i `workspace/data_sources.yml`. Se
   [Legge til en datakilde](legge-til-datakilde.md).

## Ta et skjema ut av et miljø

Å fjerne et miljø fra listen sletter skjemaet der. Følg
[Slette et skjema](opprette-skjema-og-gi-tilgang.md#slette-et-skjema).

## Feilsøking

??? failure "Ingen plankommentar for miljøet"

    Miljøet er ikke slått på for config-repoet ditt. Be Dataspeilet om å slå det på, se
    [Før du begynner](#fr-du-begynner).

??? failure "`environments can only be dev, stage and prod ([] = off).`"

    Bruk bare `dev`, `stage` og `prod` i listen.

??? failure "`A volume's environments must also be in its schema's environments`"

    Legg til miljøet på skjemaet også, eller fjern det fra volumet.

??? failure "Planen for det nye miljøet gir ingen tilgang"

    Gruppene har ingen medlemmer i det miljøet. Fyll inn `workspace/groups.yml`.

## Relatert innhold

- [Lese planen på en pull request](lese-pull-request-planen.md)
- [Selvbetjent konfigurasjon](../../referanse/selvbetjening-config-repo.md): alle filer og
  felt
- [Deploye til produksjon med GitHub Actions](../utvikle-og-deploye/deploye-til-produksjon.md):
  teamets kode, ikke oppsettet
