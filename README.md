# eessi-pensjon-documentation-api
Backend for [eessi-pensjon-documentation](https://github.com/navikt/eessi-pensjon-documentation),
dokumentasjonsportalen for EESSI Pensjon.

| Miljø | URL |
|---|---|
| dev-gcp | https://eessi-pensjon-documentation-api.intern.dev.nav.no |

## Stack

Kotlin, Spring Boot (Web MVC, Security OAuth2 Resource Server, Actuator) og Maven.
Bruk JDK-en angitt i `java.version` i [pom.xml](pom.xml).

## Endepunkter

| Endepunkt | Tilgang | Beskrivelse |
|---|---|---|
| `GET /api/ping` | Entra ID-token | Svarer med status, applikasjonsnavn, tidspunkt og `navIdent` fra tokenets `NAVident`-claim |
| `GET /actuator/health/{liveness,readiness}` | Åpen | Helsesjekker for NAIS |
| `GET /actuator/prometheus` | Åpen | Metrikker |

Alle andre kall krever et gyldig Entra ID-token med denne appen som audience. Frontenden henter det
som on-behalf-of-token via Texas. Inbound access policy slipper bare inn `eessi-pensjon-documentation`.
Dette gjelder Nais-oppsettet. Lokalprofilen deaktiverer tokenvalidering.

## Utvikling lokalt

Krever Maven og JDK-en fra `pom.xml`. Kjør kommandoene fra dette repoet.

```bash
mvn clean verify                                  # bygg og tester
mvn spring-boot:run -Dspring-boot.run.profiles=local # http://localhost:8080, ingen autentisering
```

I en annen terminal kan du sjekke API-et:

```bash
curl http://localhost:8080/api/ping
```

Ikke bruk `local` i Nais. Profilen gjør alle kall åpne, se
[SecurityConfig](src/main/kotlin/no/nav/eessi/pensjon/documentation/config/SecurityConfig.kt).

## Konfigurasjon

I Nais validerer Spring Security tokenet mot `AZURE_OPENID_CONFIG_ISSUER`,
`AZURE_OPENID_CONFIG_JWKS_URI` og `AZURE_APP_CLIENT_ID`. Nais leverer disse gjennom
Entra ID-oppsettet. Se [application.yml](src/main/resources/application.yml) og
[Nais-manifestet](.nais/nais.yaml).

## Bygg og deploy

[Workflowen](.github/workflows/build-deploy.yaml) bygger og tester på PR-er.
Push til `main` eller manuell kjøring bygger image og deployer til dev-gcp med
[.nais/nais.yaml](.nais/nais.yaml) og [.nais/dev.yaml](.nais/dev.yaml).
Repoet har ikke et prod-manifest.

## Drift og kontakt

Nais bruker Actuator-endpointene i tabellen over til helsesjekker og metrikker.
Manifestet konfigurerer logger til Loki og Elastic og automatisk Java-instrumentering.
Teamet er `eessipensjon`. Meld spørsmål og feil som issues i repoet.

## Lisens

[MIT](LICENSE).
