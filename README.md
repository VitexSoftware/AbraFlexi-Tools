# Tools for AbraFlexi
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Packaging: deb](https://img.shields.io/badge/packaging-.deb-red?logo=debian&logoColor=white)

Set of commandline tools for interaction with AbraFlexi server

[![wakatime](https://wakatime.com/badge/user/5abba9ca-813e-43ac-9b5f-b1cfdf3dc1c7/project/de981fb2-c103-4203-a51a-104ed0489608.svg)](https://wakatime.com/badge/user/5abba9ca-813e-43ac-9b5f-b1cfdf3dc1c7/project/de981fb2-c103-4203-a51a-104ed0489608)

![Project Logo](abraflexitools.svg?raw=true)

AbraFlexi Get
-------------

Obtain record data from AbraFlexi


Usage:

    fbget -eevidence-name -iRowID [-u] [-cpath] [column names to show] 

**-p** path to custom config file
**-u** show record URL 

Example:

```shell
~$ fbget -v -u -c /etc/abraflexi/localhost-client.json -e adresar -i 666 kod nazev
https://localhost:5434/c/spoje_net_s_r_o_/adresar/666&detail=custom:kod,nazev
```

```json
{
    "external-ids": [
        "ext:subreg:36699",
        "ext:ipex:58487"
    ],
    "id": "666",
    "kod": "VITEX",
    "nazev": "V\u00edt\u011bzslav Dvo\u0159\u00e1k",
    "kontakty": [
        {
            "id": "2371"
        }
    ]
}
```

AbraFlexi PUT
-------------

Insert or update record data in AbraFlexi

Usage:

    fbput -eevidence -iRowID [-cpath] [-u] [--colum-name=value] [--colum-name2=value2] ...

**-p** path to custom config file
**-u** show record URL 

Example:

fbput.php --evidence adresar -i 333 -u --nazev=Zmeneno

```
https://demo.abraflexi.eu:5434/c/demo/adresar/333
{"winstrom":{"@version":"1.0","success":"true","stats":{"created":"0","updated":"1","deleted":"0","skipped":"0","failed":"0"},"results":[{"id":"333","request-id":"333","ref":"
```

![fbcp](fbcp.svg?raw=true)

AbraFlexi company Copy
---------------------

Copy one AbraFlexi company to another AbraFlexi

Usage:

    fbcp https://user:password@abraflexi.source.cz:5434/c/firma_a_s_  https://user:password@abraflexi.destination.cz:5434/c/firma_a_s_  [production] 

Use **production** parameter to keep EET,  Auto Sending Mails and WebHooks enabled in restored company.

Example:

```
fbcp https://lgn:pwd@company.abraflexi.eu:5434/c/company_name https://lgn2:pwd2@vitexsoftware.abraflexi.eu:5434/c/company_name
04/14/18 13:57:18 `FlexiPeeHP\Company`  ⓘ saving backup
04/14/18 13:57:25 `FlexiPeeHP\Company`  ❁ backup saved
04/14/18 13:57:26 `FlexiPeeHP\Company`  ⓘ Remove company before restore
04/14/18 13:57:27 `FlexiPeeHP\Company`  ☠ JSON Decoder: Syntax error
04/14/18 13:57:27 `FlexiPeeHP\Company`  ⚙ ok
04/14/18 13:57:27 `FlexiPeeHP\Company`  ❁ restore begin
04/14/18 13:57:58 `FlexiPeeHP\Company`  ❁ backup restored
```


Create New Company in AbraFlexi
------------------------------

```
    fbnc  new_company_name
    fbnc  https://user:password@abraflexi.source.cz:5434/c/nova_firma_a_s_
```

Delete Company in AbraFlexi
--------------------------

```
    fbdc company_to_delete
    fbdc https://user:password@abraflexi.source.cz:5434/c/smazat_firma_a_s_
```

Configuration file example
--------------------------

```json
{
    "ABRAFLEXI_URL": "https:\/\/demo.abraflexi.eu:5434",
    "ABRAFLEXI_LOGIN": "winstrom",
    "ABRAFLEXI_PASSWORD": "winstrom",
    "ABRAFLEXI_COMPANY": "demo"
}
```
Default config file location is /etc/abraflexi/client.json ( also provided by [abraflexi-client-config](https://github.com/VitexSoftware/abraflexi-client-config) debian package )

WebHooks Wipe
-------------

Drop all webHooks

```
    fbwhwipe [custom config file] 
```

WebHook establish
-----------------

Register new webhook in AbraFlexi

```
    fbwh  http://webhook.processor/url [xml|json] [custom/config.json]
```

Fake Address Generator
----------------------


```shell
abraflexi-fake-address --config=../tests/client.json -i 10
```

create 10 fake address


Benchmark
---------

Count time of several operations speed upon given company/database.
The benchmark always prepares required test records (bank account, cash register, pricelist) before running.

Options:

 * -c   - number of cycles
 * -d   - delay in seconds between each operation
 * -o   - output file path (default: RESULT_FILE env or stdout)
 * -e   - path to .env configuration file
 * -v   - show version and exit

```shell
abraflexi-benchmark -c 10 -d 1
```

The quickest way to run the benchmark against the instance configured in `.env`:

```shell
make benchmark
```

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `ABRAFLEXI_URL` | — | AbraFlexi server URL |
| `ABRAFLEXI_LOGIN` | — | Login username |
| `ABRAFLEXI_PASSWORD` | — | Login password |
| `ABRAFLEXI_COMPANY` | — | Company code |
| `ABRAFLEXI_BANK` | `BANKOVNÍ ÚČET` | Bank account code used for bank-move tests |
| `ABRAFLEXI_BANK_DOCTYPE` | `STAND` | Bank document type code (`typDokl`); must exist in the target company |

The JSON report output conforms to the [MultiFlexi report schema](https://raw.githubusercontent.com/VitexSoftware/php-vitexsoftware-multiflexi-core/refs/heads/main/schema/report.json):

```json
{
    "producer": "abraflexi-benchmark",
    "status": "success",
    "timestamp": "2026-02-27T15:44:59+01:00",
    "message": "Benchmark completed: 10 cycles with 1s delay",
    "metrics": {
        "pass_10_address_read": "0.123",
        "pass_10_address_write": "0.456",
        "cycles": 10,
        "delay": 1
    }
}
```

![Result](benchmark-result.png?raw=true)


## Payment Simulator

Simulates realistic customer payment behaviour in AbraFlexi bank evidence.
Intended for continuous integration testing of the reminder and matcher pipeline
on a test company without affecting real customers.

```shell
abraflexi-payment-simulator
```

### Customer profiles

Assign one of the following AbraFlexi labels to a customer to control their simulated behaviour:

| Label | Behaviour |
|---|---|
| `SIM_REGULAR` | Pays the exact invoice amount every run (default when no label set) |
| `SIM_LATE_DOUBLE` | Skips one cycle; pays all outstanding invoices when ≥ 2 are unpaid |
| `SIM_OVER_PAYER` | Pays 1–50 CZK more than owed (creates overpayment) |
| `SIM_UNDER_PAYER` | Pays 1–50 CZK less than owed (leaves a remainder) |
| `SIM_TYPO_VARSYM` | Pays the correct amount but with a mangled variable symbol (one digit missing or extra) |
| `SIM_NON_PAYER` | Never pays (triggers reminder escalation → `NEPLATIC` → `ODPOJENO`) |

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `ABRAFLEXI_URL` | — | AbraFlexi server URL |
| `ABRAFLEXI_LOGIN` | — | Login username |
| `ABRAFLEXI_PASSWORD` | — | Login password |
| `ABRAFLEXI_COMPANY` | — | Company code |
| `ABRAFLEXI_BANK` | — | Bank account code for simulated payments (**required**) |
| `ABRAFLEXI_BANK_DOCTYPE` | `STANDARD` | Document type code (`typDokl`) |
| `RESULT_FILE` | `php://stdout` | Path to write JSON result report |
| `EASE_LOGGER` | `console\|syslog` | Log output target |

### JSON output

```json
{
    "exitcode": 0,
    "status": "success",
    "timestamp": "2026-06-24T10:00:00+02:00",
    "message": "Created: 4 payments, Skipped: 1 (NON_PAYER/LATE), Errors: 0",
    "metrics": { "created": 4, "skipped": 1, "errors": 0 },
    "payments": [
        { "invoice": "FV-2026-0042", "profile": "REGULAR", "amount": 1200.0, "varSym": "20260042", "action": "payment_created" },
        { "invoice": "FV-2026-0043", "profile": "TYPO_VARSYM", "amount": 800.0, "varSym": "2026043", "action": "payment_created" },
        { "invoice": "FV-2026-0044", "profile": "NON_PAYER", "action": "skipped" }
    ]
}
```

### MultiFlexi runtemplate

Register the app in MultiFlexi and create an hourly runtemplate via the CLI:

```shell
# Register the app (done once after package installation)
multiflexi-cli app:import multiflexi/payment_simulator.multiflexi.app.json

# Create the runtemplate (replace company slug and config values)
multiflexi-cli run-template:create \
  --name "Payment Simulator – spoje_net_s_r_o_" \
  --app_uuid "55dcc221-b5d0-4656-95e6-e8b5e41ca92a" \
  --company "spoje_net_s_r_o_" \
  --cron "0 * * * *" \
  --active true \
  --config ABRAFLEXI_BANK=RB1328660
```

## Certificate Updater

Generate or renew HTTPS certificate for AbraFlexi server.

```
abraflexi-certbot
```

The tool reads the connection details (`ABRAFLEXI_URL`, `ABRAFLEXI_LOGIN`,
`ABRAFLEXI_PASSWORD`) from the environment or the `.env` file and uploads the
Let's Encrypt certificate via the AbraFlexi REST API endpoint `/certificate`.
The host name from `ABRAFLEXI_URL` is the name of the certbot lineage in
`/etc/letsencrypt/live/<host>/`.

### Prerequisites

The certificate must be obtained and renewed by [Certbot](https://certbot.eff.org/)
(Let's Encrypt). The tool expects the certificate files to be present in
`/etc/letsencrypt/live/<domain>/`.

The updater appends the matching trusted root CA from the system CA bundle,
which AbraFlexi requires, and does not write the private key to the working
directory. It exits with an error if the chain, RSA key, or upload is invalid.

### ⚠️ Required: Force RSA key type in Certbot

**AbraFlexi only supports RSA private keys.** Since 2024, Let's Encrypt issues
ECDSA (EC) keys by default. Uploading an EC certificate results in the error:

```
BCECPrivateKey cannot be cast to RSAPrivateCrtKey
```

You must explicitly configure Certbot to use an RSA key for the certificate
used by AbraFlexi.

**Edit the renewal configuration file** for your domain:

```
/etc/letsencrypt/renewal/<your-domain>.conf
```

Add or update the following lines in the `[renewalparams]` section:

```ini
[renewalparams]
key_type = rsa
rsa_key_size = 4096
```

**Example** (`/etc/letsencrypt/renewal/abraflexi.example.com.conf`):

```ini
# renew_before_expiry = 30 days
version = 2.9.0
archive_dir = /etc/letsencrypt/archive/abraflexi.example.com
cert = /etc/letsencrypt/live/abraflexi.example.com/cert.pem
privkey = /etc/letsencrypt/live/abraflexi.example.com/privkey.pem
chain = /etc/letsencrypt/live/abraflexi.example.com/chain.pem
fullchain = /etc/letsencrypt/live/abraflexi.example.com/fullchain.pem

[renewalparams]
authenticator = standalone
key_type = rsa
rsa_key_size = 4096
```

After editing the file, force a renewal to immediately generate an RSA certificate:

```bash
certbot renew --cert-name <your-domain> --force-renewal
```

Verify the key type before running `abraflexi-certbot`:

```bash
openssl pkey -in /etc/letsencrypt/live/<your-domain>/privkey.pem -text -noout | head -3
# Expected output: RSA Private-Key (not EC Private-Key)
```

### Automatic renewal via deploy hook

To automatically upload the certificate to AbraFlexi after each renewal,
create a deploy hook at `/etc/letsencrypt/renewal-hooks/deploy/abraflexi.sh`.
Certbot runs hooks without your environment, so load the credentials
(`ABRAFLEXI_URL`, `ABRAFLEXI_LOGIN`, `ABRAFLEXI_PASSWORD`) from a root-only file:

```bash
#!/bin/bash
set -euo pipefail
set -a; . /etc/abraflexi-certbot/credentials; set +a
abraflexi-certbot
```

```bash
chmod +x /etc/letsencrypt/renewal-hooks/deploy/abraflexi.sh
```

Certbot will execute this script automatically after every successful renewal.


## MultiFlexi

Tools for AbraFlexi is ready for run as [MultiFlexi](https://multiflexi.eu) application.
See the full list of ready-to-run applications within the MultiFlexi platform on the [application list page](https://www.multiflexi.eu/apps.php).

[![MultiFlexi App](https://github.com/VitexSoftware/MultiFlexi/blob/main/doc/multiflexi-app.svg)](https://www.multiflexi.eu/apps.php)

## Installation

There is repository for Debian/Ubuntu Linux distributions:

```shell
sudo apt install lsb-release wget apt-transport-https bzip2

wget -qO- https://repo.vitexsoftware.com/keyring.gpg | sudo tee /etc/apt/trusted.gpg.d/vitexsoftware.gpg
echo "deb [signed-by=/etc/apt/trusted.gpg.d/vitexsoftware.gpg]  https://repo.vitexsoftware.com  $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/vitexsoftware.list
sudo apt update

sudo apt install abraflexi-tools
```

![Debian Installation](https://raw.githubusercontent.com/VitexSoftware/AbraFlexi-Tools/master/debian-screenshot.png "Debian example")

We use:

  * [PHP Language](https://secure.php.net/)
  * [PHP AbraFlexi](https://github.com/Spoje-NET/php-abraflexi) - Library for Interaction with [AbraFlexi](https://abraflexi.eu/)
  * [Ease Core](https://github.com/VitexSoftware/php-ease-core) - Glue & Tool Set 

Thanks to:
----------

 * [PureHTML](https://purehtml.cz/) & [Spoje.Net]( https://spoje.net/ )  for support
 * [Abra](https://abra.eu) for [AbraFlexi](https://abraflexi.eu/)
