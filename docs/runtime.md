# Development runtime pins

**Pinned project runtimes (29 November 2026):**

| Runtime | Exact version | Reason |
|---|---:|---|
| Python | `3.14.10` | Supported bug-fix branch with a mature scientific Python compatibility baseline. |
| Node.js | `26.13.1` | Active LTS release line. |

## Version files

- `.python-version` pins the Python interpreter version for compatible version managers.
- `.nvmrc` pins the Node.js version for nvm-compatible tooling.
- The Python version must also be used by local virtual environments and later backend/pipeline Docker and CI configuration.
- The Node.js version must be used for local frontend development and CI.

## Official verification references

- Python release status: https://devguide.python.org/versions/
- Python downloads/releases: https://www.python.org/downloads/
- Node.js release schedule: https://github.com/nodejs/Release
- Node.js official downloads: https://nodejs.org/en/download/

The project pins Python 3.14 rather than the newly released 3.15 line to use a more mature scientific-package compatibility window. The current scikit-learn documentation identifies Python 3.14 as supported by its 1.8 line; dependency versions will be pinned and tested when backend/pipeline manifests are introduced.

## Local verification

Run:

```powershell
python --version
node --version
npm --version
```

Expected interpreter outputs:

```text
Python 3.14.10
v26.13.1
```

The npm version is bundled with the installed Node.js distribution and should be recorded in the setup evidence. Do not install packages globally.
