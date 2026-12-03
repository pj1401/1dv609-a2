# Assignment 2
Assignment 2 i 1DV609

Valt projekt: [FlaskBB](https://github.com/flaskbb/flaskbb)

## Projektet

**FlaskBB**

|  |  |
| --- | --- |
| Repo | [GitHub](https://github.com/flaskbb/flaskbb) |
| Docs | [documentation](https://flaskbb.readthedocs.io/en/latest/) |
| Webbplats | [flaskbb.com](https://flaskbb.com/) |
| FlaskBB forum i produktion | [forums.flaskbb.com](https://forums.flaskbb.com/) |

Ett internetforum som körs på serversidan. Det är skrivet i Python och använder Flask.

Några funktioner:

- Organisera inlägg i kategorier
- Skapa inlägg i markdown
- Användare kan ladda upp egna profilbilder
- Gruppbaserad åtkomst (admin, member)
- Adminpanel
- Design: Använd något av dem existerande teman eller skapa ett eget

**Stack**

|  |  |
| --- | --- |
| Språk | Python |
| Ramverk | Flask, Jinja |
| Databas | PostgreSQL |
| Testramverk | pytest |
| Produktion | Docker Compose: [Docker Deployment](https://flaskbb.readthedocs.io/en/latest/production/docker/), Manuellt: [Production & Deployment](https://flaskbb.readthedocs.io/en/latest/production/deployment/) |

## Krav

[Features](https://github.com/flaskbb/flaskbb#features)

## Utveckling

Projektet började september 2013. Första releasen `v1.0` släpptes maj 2017.
Mellan september 2021 (`v2.1`) och februari 2026 (`v2.2`) var det en paus mellan releases.<br>
`v3.0` släpptes i november 2026.

`v3.0` hade en att-göra-lista. Just nu finns ingen ny lista.
Inga nya issues. Men gamla issues har stängts i år, så jag antar att gamla issues är planerade att avslutas.

## Testnings strategi

Genomförda tester: [TEST_REPORT.md](./TEST_REPORT.md)

### Automatiska tester

 - Instruktioner: [Contributing.md#contributing-code](https://github.com/flaskbb/flaskbb/blob/master/CONTRIBUTING.md#contributing-code)
 - Använder `pytest`.
 - Testerna finns i `/tests`.
 - Körs med `make test` eller `uv run pytest`.
 - För att skapa JUnitXML fil kör `uv run pytest --junit-xml=test-results.xml`
 - Körs på pull requests or när `master` branch uppdateras.

### Manuella tester

Manuella tester finns inte formellt dokumenterat. Men manuell testning sker utifrån listan av features.
