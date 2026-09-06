# IOC Triage CLI — Analyst Guide

IOC Triage CLI gathers DNS, registration, and threat-intelligence context for public IP addresses, domains, and hostnames.

It supports analyst judgment. It does not automatically determine whether an indicator is benign or malicious.

## Get started

See the [README](https://github.com/jdeshazo1/ioc-triage-cli#readme) for installation, provider accounts, and configuration.

Both commands run the same tool:

- `ioc-triage`
- `ioc-lookup`

The examples below assume your installation's virtual environment is activated. Otherwise, use the full path to the installed command.

Check the available options and configuration without querying providers:

```sh
ioc-triage --help
ioc-triage --env-file "/absolute/path/to/private/config.env" --check-config
```

`--check-config` reports whether credentials are configured. It does not display their values or verify that they authenticate successfully.

## Choose an appropriate target

Supported inputs include:

- IPv4 and IPv6 addresses.
- Public domains.
- Public hostnames, such as individual subdomains.
- URLs, which are reduced to their hostname.

A URL lookup does not investigate its path, query string, or downloaded content. File hashes are not supported.

Only query indicators you are authorized to disclose to external services. Avoid internal hostnames, private incident details, and sensitive URLs. DNS resolution may reach authoritative infrastructure.

## Investigate one indicator

Replace the placeholder with an approved IP address:

```sh
ioc-triage --env-file "/absolute/path/to/private/config.env" "<APPROVED_IP>" --output json
```

For a domain or public hostname:

```sh
ioc-triage --env-file "/absolute/path/to/private/config.env" "<APPROVED_DOMAIN_OR_HOSTNAME>" --max-hosts 5 --output json
```

Do not run the placeholders literally.

A smaller `--max-hosts` value limits hostname correlation work. It does not set a time limit for the entire investigation.

## Investigate a list

Create a plain-text file containing one approved indicator per line. Blank lines and lines beginning with `#` are ignored.

```sh
ioc-triage --env-file "/absolute/path/to/private/config.env" --file "/absolute/path/to/targets.txt" --output json
```

Batch processing performs external lookups for the supplied indicators. Provider access limits still apply.

## Understand the evidence

| Source | What it contributes |
| --- | --- |
| DNS | Current records and address resolution, including PTR lookups for IP targets |
| WHOIS | Registration and network information |
| IPinfo Lite | ASN, organization, country, and continent context |
| Certificate Transparency | Names found through crt.sh or the Cert Spotter fallback |
| urlscan.io | Existing scan history; the tool does not submit new scans |
| VirusTotal | Available IP/domain analysis statistics and reputation context |
| AbuseIPDB | Reporting context for directly entered IP targets |
| GreyNoise Community | Available noise and RIOT context for public IPv4 targets |
| ThreatFox | Search results for the normalized indicator |

Coverage varies by provider and indicator. Missing credentials, unavailable services, and no results are different conditions.

### Interpret associations carefully

- A DNS `MATCH` means a hostname resolved to the compared IP at lookup time. It does not prove ownership.
- Domain correlations are limited to the target and its subdomains.
- External hostnames found in urlscan history are separate scan-associated evidence.
- A cloud ASN or generic PTR record does not identify a hosting customer's identity.
- Shared hosting, CDNs, and changing DNS assignments can connect unrelated activity to the same IP.
- Missing Anycast information is displayed as “Not provided by Lite.” It is not equivalent to `false`.

### A no-hit is not a clean bill of health

A provider may have no record because an indicator is new, outside its coverage, or not previously reported.

Likewise, a detection or abuse report needs context. Compare observation dates, report details, and the indicator's current role before deciding what action to take.

## Apply results to a case

1. Record why the indicator is under investigation and when it was observed.
2. Run the lookup and note any unavailable providers.
3. Compare provider observation dates with the incident timeline.
4. Check firewall, proxy, DNS, EDR, and other authorized internal telemetry.
5. Document supporting and conflicting evidence.
6. Decide whether to investigate further, monitor, escalate, or take action under your organization's procedures.

Do not block or allow an indicator solely because one provider returned a score or no-hit.

## Save and handle reports

Reports are written to the directory from which you run the command.

- JSON preserves structured results and original evidence.
- CSV provides a summary suitable for review in spreadsheet software.
- Output filenames begin with `ioc_lookup_results_` and include a timestamp.

To request CSV:

```sh
ioc-triage --env-file "/absolute/path/to/private/config.env" "<APPROVED_IP>" --output csv
```

Reports contain data from external sources. CSV output prefixes potential formula strings with an apostrophe; preserve that protection when importing or editing reports.

Store reports according to your case-handling and retention requirements. Do not attach private configuration files or credentials to cases or GitHub issues.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Command not found | Activate the installation environment or use the command's full path |
| Credentials appear missing | Use `--env-file` with the correct absolute path |
| A changed key is not taking effect | Exported environment variables take precedence over values in the configuration file |
| Authentication or access error | Check the provider account, credential validity, and subscription eligibility |
| Rate-limit response | Check the provider's limits; the tool does not retry automatically |
| DNS or WHOIS command unavailable | Ensure `dig` and `whois` are on PATH; use macOS, Linux, or WSL for full support |
| Provider timeout | Review available partial results; a timeout is not a no-hit |
| Report cannot be found | Check the working directory used when launching the command |

By default, the CLI reads `.env` from the current working directory. It does not search parent directories or automatically load a file beside the installed module.

Use `--no-env` to disable dotenv loading and rely on exported variables. It cannot be combined with `--env-file`.

## Current limitations

- No full-URL or file-hash investigation.
- No port scanning, exploitation, crawling, malware downloads, or IOC submissions.
- No automatic AbuseIPDB or GreyNoise enrichment of domain-resolved IPs.
- No automatic HTTP retries.
- Provider failures may leave partial results and do not currently produce a nonzero CLI exit code.
- Correlation and displayed results are bounded; reports are not exhaustive.
- Offline tests validate mocked behavior, not current provider availability or every platform.
- Report formats are not a stable, versioned API.

## Report a problem

Use [GitHub Issues](https://github.com/jdeshazo1/ioc-triage-cli/issues).

Include your operating system, Python version, command options, and a sanitized description of expected and actual behavior. Remove credentials and sensitive indicators before sharing output.