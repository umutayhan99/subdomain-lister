# Subdomain Lister

Simple Python CLI utility that reads candidate prefixes from `subdomainlist.txt` and sends HTTP requests to discover active subdomains for a target domain.

## Requirements

- Python 3.x
- `requests`

## Usage

```bash
git clone https://github.com/umutayhan99/subdomain-lister.git
cd subdomain-lister

pip install requests
python main.py
```

Update `target_input` in `main.py` with the target domain and customize `subdomainlist.txt` as needed.

## Disclaimer

Use this tool strictly against domains and infrastructure you own or have explicit written authorization to test.
