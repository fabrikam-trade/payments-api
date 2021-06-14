# payments-api

Payment capture and settlement hand-off for Fabrikam Trade.

Consumes the Contoso Platform SDK (`Contoso.Platform.Sdk`, pinned at 1.4.2 — see
`packages/`) for service identity and outbound HTTP conventions.

## Build

    docker build -f src/Fabrikam.Payments.Api/Dockerfile -t fabrikam-payments-api .

## Run

Listens on port 5000 in the container.

## Deployment

Octopus project *Trade – Payments*. Runbook is on the wiki:
https://wiki.fabrikam.example/display/TRADE/payments-runbook

## Endpoints

| Path | |
|---|---|
| `/` | service descriptor |
| `/healthz` | liveness |

---

*Fabrikam is a fictional company. This repository is part of a deliberately
vulnerable, synthetic demo environment built for the
[Burndown Security](https://www.youtube.com/@burndownsecurity) YouTube channel.
Nothing here is production software — do not deploy it.*
