# cache-header-audit

Requests a URL and scores its HTTP cache headers.

## Install

Requires Python 3.10 or newer.

```bash
git clone https://github.com/mertefekurt/cache-header-audit.git
cd cache-header-audit
python -m pip install .
```

## Example

```bash
cache-header-audit https://example.com
```

```text
url                  score  grade  primary issue
---------------------------------------------------------------
https://example.com     25    F    missing Cache-Control header
```

## Details

- Pass several URLs to compare them.
- `--fail-under SCORE` exits with `2` when a URL scores too low.
- `--method GET` helps with servers that do not answer `HEAD` requests.
- `--json` prints the full report.
- The score is a heuristic. Private pages often should not be cached at all.

## Development

```bash
python -m pip install -e . pytest
pytest
```

## License

[MIT](LICENSE)
