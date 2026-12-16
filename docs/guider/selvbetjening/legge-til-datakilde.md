---
title: Legge til en datakilde
description: Hvordan du lar et eksternt system sende filer til teamets landing zone ved å legge til en datakilde i config-repoet, og hvordan du fjerner den igjen.
diataxis: how-to
---

# Legge til en datakilde

Denne veiledningen viser hvordan du lar et eksternt system sende filer til teamets landing
zone. Du legger til systemet som en datakilde i config-repoet. Det får da sin egen IAM-rolle
i AWS, som det bruker til å laste opp filer.

!!! note "Bare for systemer med egen AWS-konto"
    En datakilde i config-repoet logger inn fra sin egen AWS-konto. For et system uten
    AWS-konto ber du Dataspeilet om en avsender med tilgangsnøkler, se
    [Laste opp filer til landing zone](../hente-inn-data/laste-opp-til-landing-zone.md).

## Før du begynner

Be eierne av systemet som skal sende, om AWS-konto-ID-en deres, eller om ARN-en til rollen
som skal sende filene.

## Legge til datakilden

1. Åpne `workspace/data_sources.yml` på en ny branch.
2. Legg til datakilden under miljøet.

    ```yaml
    environments:
      dev:
        booking:
          trusted_principal_arns:
            - arn:aws:iam::123456789012:root
          confidentiality: [green]
    ```

    - Navnet, her `booking`, blir en del av rollenavnet og mappen i bøtta. Bruk små
      bokstaver, tall og `-`, og høyst 31 tegn.
    - `trusted_principal_arns` lister opp hvem som kan bruke rollen: AWS-kontoen til
      systemet som sender, eller én rolle i den kontoen.
    - `confidentiality` sier hvilke mapper kilden kan skrive til. Utelat feltet for å
      tillate `green`, `yellow` og `red`.

3. Åpne en pull request. Plankommentaren viser ➕ `New data source`.
4. Se nøye over `trusted_principal_arns`, og merge.

    !!! warning "Den som står i listen, kan skrive til landing zonen"
        Sjekk at konto-ID-en i `trusted_principal_arns` er den riktige.

5. Be Dataspeilet i
   [#dig-databricks-brukerforum](https://oslokommune.slack.com/archives/C0CJUDQ5W3T) om
   rolle-ARN-en og den eksterne ID-en til datakilden. Den eksterne ID-en er en hemmelighet,
   og Dataspeilet deler den gjennom 1Password.
6. Send rolle-ARN-en til eierne av systemet som skal sende. De trenger rolle-ARN-en og den
   eksterne ID-en for å logge inn som rollen fra sin egen AWS-konto. Hvordan de setter det
   opp og laster opp en fil, er beskrevet i
   [Laste opp filer til landing zone](../hente-inn-data/laste-opp-til-landing-zone.md#laste-opp-med-iam-rolle-anbefalt).

Systemet kan da skrive til `s3://<landing zone-bøtta>/booking/green/`.

## Fjerne en datakilde

1. Fjern datakilden fra `workspace/data_sources.yml`.
2. Åpne en pull request. Plankommentaren viser ⚠️ `Data source ... removed`.
3. Få en i teamet til å se over, og merge.

Slettingen skjer i den vanlige deployen etter merge. Det trengs ikke noe ekstra steg, slik
det gjør for skjemaer og volumer. Rollen og den eksterne ID-en blir slettet, og systemet
kan ikke lenger sende filer.

Filer som allerede ligger i landing zonen, blir liggende. De slettes ikke automatisk, se
[Landing zone](../../referanse/landing-zone.md#sletting-og-oppbevaring). Livssyklusregler
som sletter gamle filer per datakilde, er planlagt i en senere versjon av config-repoet.

## Feilsøking

??? failure "`Source names in workspace/data_sources.yml: lowercase letters, digits and ...`"

    Navnet på datakilden bryter regelen: små bokstaver, tall og `-`, og høyst 31 tegn. Gi
    datakilden et nytt navn.

??? failure "`trusted_principal_arns in workspace/data_sources.yml must be IAM ARNs`"

    Skriv hele ARN-en, for eksempel `arn:aws:iam::123456789012:root`.

??? failure "`Unknown key(s) in workspace/data_sources.yml`"

    Bruk bare `trusted_principal_arns` og `confidentiality`.

## Relatert innhold

- [Selvbetjent konfigurasjon](../../referanse/selvbetjening-config-repo.md#data_sourcesyml):
  feltene i `data_sources.yml`
- [Landing zone](../../referanse/landing-zone.md): bøtta, mappene og rollene
- [Sette opp Auto Loader](../hente-inn-data/auto-loader.md): les filene inn i bronze
- [Selvbetjent konfigurasjon](../../om-plattformen/konsepter/selvbetjening-config-repo.md):
  hvem som eier hva
