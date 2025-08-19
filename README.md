# Splunk-search-pro-nelogujici-servery

| metadata type=hosts index=linux
| search host IN (
    "gusto-gitlab",
    "gusto-webproxy",
    "gusto-prd-app",
    "gitlab.gcdev.cz",
    "gusto-tst-app",
    "GUSTO-PRD-APP",
    "GUSTO-PRD-DB",
    "REKREA-PRD-APP",
    "REKREA-PRD-DB",
    "odi-cms-uat-01",
    "ODI FE UAT 01",
    "odi-db-uat-keycloak-dev-01",
    "keycloak-uat-01",
    "GUSTO-GITLAB",
    "GUSTO-REP-DB",
    "GUSTO-TST-APP",
    "GUSTO-TST-DB",
    "REKREA-TST-APP",
    "REKREA-TST-DB"
)
| where lastTime < relative_time(now(), "-24h@h")
| eval last_event=strftime(lastTime, "%Y-%m-%d %H:%M:%S")
| eval offline_for = round((now() - lastTime)/3600, 1) . "h"
| table host last_event offline_for
