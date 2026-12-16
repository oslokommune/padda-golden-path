---
title: Selvbetjent konfigurasjon
description: Hvorfor et team styrer skjemaer, tilgang, gruppemedlemmer og datakilder i sitt eget config-repo, og hvordan arbeidet er delt mellom teamet og Dataspeilet.
diataxis: explanation
---

# Selvbetjent konfigurasjon

Et selvbetjent konfigurasjons-repository, eller bare config-repo, er et GitHub-repo der et
team beskriver sitt eget oppsett i Databricks i YAML-filer: skjemaer og volumer, hvem som
har tilgang til dem, hvem som er med i teamets grupper, og hvilke eksterne systemer som
kan sende filer til landing zonen. En endring gjøres med en pull request, og den utføres
automatisk etter merge. Denne siden forklarer hvorfor det fungerer slik, hvem som eier hva,
og hvilke begrensninger som er der med vilje.

Stegene for hver oppgave finner du i veiledningene under «Selvbetjening». Start med
[Lese planen på en pull request](../../guider/selvbetjening/lese-pull-request-planen.md).
Filene og feltene er beskrevet i
[referansen](../../referanse/selvbetjening-config-repo.md).

## Det store bildet

```mermaid
flowchart LR
    A["Rediger YAML<br>på en branch"] --> B["Pull request"]
    B --> C["Sjekker og en plan<br>som kommentar"]
    C --> D["Gjennomgang<br>i teamet"]
    D --> E["Merge"]
    E --> F["Deploy til<br>Databricks og AWS"]
```

Hvert team har ett config-repo. Det er laget fra en mal som Dataspeilet vedlikeholder.

!!! warning "Rediger bare filene i `workspace/`"
    Teamet redigerer bare filene i mappen `workspace/`. Alt annet i repoet,
    Terraform-koden og GitHub Actions-arbeidsflytene, kommer fra malen og leser disse
    filene. En endring utenfor `workspace/` må godkjennes av Dataspeilet, og den blir
    overskrevet ved neste oppdatering av malen.

Alle endringer gjøres med en pull request. Når en pull request åpnes, sjekkes filene
automatisk, og en plan legges inn som en kommentar. Planen forklarer med ord hva som vil
endre seg, for eksempel at en person får lesetilgang til et skjema. Ingenting endres før
pull requesten er merget.

## Hvorfor et repo og ikke en bestilling

Før config-repoet ba et team Dataspeilet om et nytt skjema, en ny avsender til landing
zonen eller et nytt medlem i en gruppe. Det fungerer, men det koster på begge sider: teamet
venter, og Dataspeilet bruker tid på endringer som teamet forstår bedre enn Dataspeilet.
Teamet vet hvilke skjemaer det trenger, og hvem som skal lese dem.

Med config-repoet tas beslutningen der kunnskapen er. Teamet skriver endringen, teamet ser
over den, og ingen venter på et annet team.

Å jobbe gjennom et repo har tre fordeler til:

- **En historikk.** Hver endring har en forfatter, en som har godkjent, og en dato. «Hvem
  ga denne personen tilgang, og når?» får du svar på i Git-loggen.
- **En gjennomgang før endringen.** En annen person i teamet leser planen før noe skjer. Et
  feil gruppenavn eller en linje som mangler, vises som en feil i pull requesten, ikke som
  en overraskelse i Databricks.
- **Samme oppsett i alle miljøer.** Et skjema beskrives én gang og slås på per miljø, så
  `dev`, `stage` og `prod` ikke sklir fra hverandre.

## Hvem eier hva

| | Dataspeilet | Teamet ditt, i config-repoet |
|---|---|---|
| Workspace | oppretter det: nettverk, compute, budsjett | jobber i det |
| Kataloger (green, yellow, red) | oppretter dem | oppretter skjemaer og volumer i dem |
| Tilgang til data | lar alle i workspacet bruke katalogene | bestemmer hvem som får tilgang til hvert skjema og volum |
| Grupper | oppretter teamets tre grupper | bestemmer hvem som er med i dem |
| Landing zone | oppretter bøtta og begrenser hva en avsender kan gjøre | legger til datakildene som kan sende filer |
| Miljøer | slår på `dev`, `stage` og `prod` for teamet | velger hvor hvert skjema og volum opprettes |
| Malen | vedlikeholder arbeidsflytene og Terraform-koden | ser over sin egen YAML |

Fordelingen følger én regel: teamet eier det som krever kunnskap om teamets data, og
Dataspeilet eier det som må være likt og trygt for alle team.

## YAML-filene er kilden

For skjemaer og volumer er filene den eneste kilden til tilgang. Det som står i filene, er
det som finnes. Tilgang som noen gir for hånd i Databricks, og som ikke står i filene, blir
fjernet ved neste deploy.

Det kan virke strengt, men alternativet er to kilder som sakte blir uenige. Hvis tilgang
kan komme både fra filene og fra klikk i Databricks, svarer ikke filene lenger på
spørsmålet «hvem kan lese dette skjemaet?». Én kilde holder svaret riktig og konsekvent.

Gruppemedlemmer fungerer litt annerledes, fordi de styres på en annen måte. Tilgangen på
et skjema eller volum styres som én samlet liste, og alt som ikke står i listen, blir
fjernet. Medlemskap styres ett og ett. Config-repoet legger til og fjerner bare de
medlemskapene som står i filene, og kjenner ikke til de andre. En person som er lagt til i
en gruppe for hånd, blir derfor ikke fjernet.

## Grupper i dag, og veien videre

Databricks har to typer grupper. Kontogrupper tilhører hele Databricks-kontoen og kan
fylles fra Entra ID. Workspace-lokale grupper finnes bare i ett workspace.

Målet for plattformen er at grupper og medlemmer kommer fra Entra ID, slik det er beskrevet
i [Roller og rettigheter](../../referanse/roller-og-rettigheter.md). Det er ikke på plass
for alle workspaces ennå, fordi det tar tid å sette opp en ny gruppe og medlemmene i Entra
ID.

Inntil da er teamets tre grupper workspace-lokale grupper som Dataspeilet oppretter, og
teamet velger medlemmene i config-repoet. Det gir teamet et oppsett som virker fra første
dag. Når et workspace går over til grupper fra Entra ID, styres medlemmene der, og denne
delen av config-repoet vil etter planen forsvinne.

## To identiteter, og ingen lagrede hemmeligheter

GitHub Actions gjør jobben, og bruker to service principals. En service principal er en
identitet for et program, ikke for en person.

- **Service principalen for pull requester** lager planen. En pull request inneholder
  endringer som ingen har sett over ennå, så denne identiteten har ingen rettigheter på
  teamets kataloger. Den kan ikke lese eller endre teamets data.
- **Service principalen for deploy** gjør endringene, og den kjører etter merge.

To identiteter betyr at kode som ingen har sett over, aldri kjører med rettigheter til å
endre noe. Det er grunnen til delingen.

Ingen av identitetene har et passord eller en nøkkel som er lagret et sted. For hver
kjøring får GitHub Actions et token som er gyldig en kort stund (GitHub OIDC). Det finnes
ingen hemmelighet i repoet som kan lekke, eller som må byttes ut.

## Sletting er et eget, bevisst steg

Å fjerne et skjema eller et volum fra filene betyr å slette det. Et slettet volum mister
filene sine. Fordi én fjernet linje kan koste data, er en sletting aldri en del av en
vanlig deploy:

- Hvis en merge ville slettet et skjema eller et volum, stopper deployen med en feil.
- Noen i teamet starter da deployen på nytt for hånd og krysser av i en boks som tillater
  slettingen.
- Et skjema som fortsatt har tabeller eller volumer, blir ikke slettet da heller. Deployen
  feiler i stedet.

Det ekstra steget er der for at en sletting skal være en beslutning, ikke et uhell.

## Grensene settes utenfor repoet

Et config-repo kan ikke gi seg selv flere rettigheter. Hva de to service principalene kan
gjøre, bestemmer Dataspeilet utenfor repoet:

- Service principalen for deploy kan bare opprette skjemaer i teamets egne kataloger.
- En datakilde får en rolle som bare når teamets landing zone. Dataspeilet setter denne
  grensen utenfor repoet, så ingen endring i repoet kan utvide den.

En feil i filene, eller en slurvete gjennomgang, blir derfor værende inne i teamets eget
område. Det er dette som gjør det trygt å la et team godkjenne sine egne endringer.

## Avveininger og begrensninger

- **En pull request er tregere enn et klikk.** For én liten endring er noen klikk i
  Databricks raskere. Pull requesten lønner seg når spørsmålet senere er hvem som endret
  hva, og hvorfor.
- **Planen på en pull request er ikke hele sannheten.** Den sammenligner filene med
  resultatet av forrige deploy, og ser ikke på Databricks selv. En endring som noen har
  gjort for hånd i Databricks, vises ikke i planen. Deployen etter merge sjekker den
  virkelige tilstanden før den endrer noe.
- **Bare teamets tre grupper.** Et team kan ikke opprette egne grupper i config-repoet
  ennå, og bare personer, med e-postadresse, kan være medlemmer. Å opprette egne grupper er
  planlagt i en senere versjon.
- **Bare struktur og tilgang.** Tabeller, jobber og pipelines opprettes ikke her. De hører
  til teamets kode, se [Declarative Automation Bundles](databricks-bundles.md).

## Relatert innhold

- [Opprette et skjema og gi tilgang](../../guider/selvbetjening/opprette-skjema-og-gi-tilgang.md)
- [Opprette et volum](../../guider/selvbetjening/opprette-volum.md)
- [Administrere gruppemedlemmer](../../guider/selvbetjening/administrere-gruppemedlemmer.md)
- [Legge til en datakilde](../../guider/selvbetjening/legge-til-datakilde.md)
- [Ta i bruk stage og prod](../../guider/selvbetjening/ta-i-bruk-stage-og-prod.md)
- [Lese planen på en pull request](../../guider/selvbetjening/lese-pull-request-planen.md)
- [Referanse for selvbetjent konfigurasjon](../../referanse/selvbetjening-config-repo.md):
  filene, feltene, rettighetene og sjekkene
- [Roller og tilgangsstyring](roller-og-tilgangsstyring.md): hvorfor tilgang følger roller
  og grupper
- [Klassifisering av sensitivitet](klassifisering-sensitivitet.md): hva green, yellow og
  red betyr
- [Roller og rettigheter](../../referanse/roller-og-rettigheter.md): hva hver rolle kan
  gjøre
- [Landing zone](../../referanse/landing-zone.md): hvor datakildene sender filene sine
