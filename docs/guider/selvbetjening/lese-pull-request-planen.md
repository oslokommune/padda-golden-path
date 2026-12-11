---
title: Lese planen på en pull request
description: Hvordan du ser over en endring i config-repoet med plankommentaren, håndterer en plan som feilet eller et varsel om sletting, og sjekker deployen etter merge.
diataxis: how-to
icon: lucide/construction
---

# Lese planen på en pull request

Denne veiledningen viser hvordan du ser over en pull request i teamets config-repo med
plankommentaren, og hvordan du sjekker deployen etterpå.

## Se over planen

1. Åpne pull requesten og finn kommentaren `Plan: <miljø>`. Det er én kommentar per miljø,
   og den oppdateres ved hver push.
2. Les statuslinjen.

    | Statuslinje | Gjør dette |
    |---|---|
    | 🟩 No changes | ingenting skjer i dette miljøet. Sjekk at det er det du venter |
    | 🟧 ... to add, ... to change, ... to destroy | les tabellen under linjen |
    | ❌ Terraform plan failed | se [Rette en plan som feilet](#rette-en-plan-som-feilet) |

3. Les tabellen linje for linje, og sammenlign med det pull requesten skal gjøre. Et
   eksempel:

    | Where | What changes |
    |---|---|
    | **Green catalog** | ➕ New schema `sales` |
    | | 🔑 `jane.doe@oslo.kommune.no` gets `SELECT`, `USE_SCHEMA` on schema `sales` |
    | **Groups** | 👤 `john.doe@oslo.kommune.no` added to `mitt-team_DATAANALYTIKERE` |

4. Sjekk hver linje ut fra tegnet.

    | Tegn | Betyr | Sjekk |
    |---|---|---|
    | ➕ | noe nytt: et skjema, et volum, tilgang til workspacet, en datakilde | er det i riktig farge og riktig miljø? |
    | 🔑 | noen får tilgang | skal denne personen ha den, og ikke mer enn dette? |
    | 🔒 | noen mister tilgang | er det meningen? |
    | ✏️ | noe endres, for eksempel rettigheter eller en kommentar | stemmer det med pull requesten? |
    | 👤 / ➖ | en person legges til i eller fjernes fra en gruppe | er det riktig person og riktig gruppe? |
    | ⚠️ | noe slettes, eller en person mister tilgang til workspacet | stopp, og avklar med forfatteren |

5. Se etter linjer du ikke ventet, og etter endringer i et miljø du ikke mente å røre.
6. Godkjenn når tabellen stemmer med hensikten til pull requesten.

Se over planen, og ikke bare YAML-filene. Én endret linje i `groups.yml` kan gi en person
tilgang til mange skjemaer, og det er bare planen som viser det.

## Rette en plan som feilet

En feil i filene vises i selve pull requesten, på ett av to steder.

| Hvor | Hva den fanger |
|---|---|
| Plankommentaren, med statuslinjen ❌ Terraform plan failed | et navn, et miljø, en principal eller en rettighet som bryter en regel |
| Sjekken **Validate**, i listen over sjekker nederst i pull requesten | YAML som ikke er gyldig, en ukjent fil eller mappe i `workspace/`, feil form i `groups.yml` |

1. For en plan som feilet: åpne **Show error** i kommentaren. For en sjekk som feilet:
   klikk på **Validate** i listen over sjekker.
2. Finn meldingen. Den sier hvilken regel som er brutt, for eksempel en principal som ikke
   er en av teamets grupper. Veiledningen for hver oppgave har en feilsøkingstabell med de
   vanlige meldingene.
3. Rett filen og push. Kommentaren og sjekken oppdateres.

For å fange det **Validate** sjekker før du pusher, kjør `make check` i repoet. Reglene i
planen sjekkes bare i pull requesten.

## Håndtere et varsel om sletting

En plan som sletter et skjema eller et volum, starter med en varselboks som lister opp det
som slettes.

- Hvis slettingen ikke er meningen, legg skjemaet eller volumet tilbake i filen og push.
- Hvis den er meningen, merge. Deployen stopper da før den sletter noe. Fullfør slettingen
  slik det er beskrevet i
  [Slette et skjema](opprette-skjema-og-gi-tilgang.md#slette-et-skjema) eller
  [Slette et volum](opprette-volum.md#slette-et-volum).

## Sjekke deployen etter merge

1. I GitHub, gå til **Actions** og åpne **Deploy**-kjøringen for din merge.
2. Les oppsummeringen. Den har én del per miljø, `Deploy: <miljø>`, med samme tabell som
   plankommentaren.
3. Hvis kjøringen er rød, åpne steget som feilet.

    | Kjøringen feiler i | Årsak | Gjør dette |
    |---|---|---|
    | Check for deletes | mergen sletter et skjema eller et volum | kjør **Deploy** for hånd på `main` med **allow_delete** krysset av, eller legg det tilbake i filen |
    | Terraform apply | en e-postadresse som ikke finnes i Databricks | rett e-postadressen i en ny pull request |
    | Terraform apply, med `allow_delete` | skjemaet har fortsatt tabeller eller volumer | slett dem, og kjør deployen på nytt |

## Relatert innhold

- [Selvbetjening config repo](../../referanse/selvbetjening-config-repo.md#plankommentaren):
  plankommentaren i referansen
- [Selvbetjening config repo](../../om-plattformen/konsepter/selvbetjening-config-repo.md#avveininger-og-begrensninger):
  hva planen ikke kan se
- [Opprette et skjema og gi tilgang](opprette-skjema-og-gi-tilgang.md)
- [Administrere gruppemedlemmer](administrere-gruppemedlemmer.md)
