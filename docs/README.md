# pickle-secure: encrypted pickles

[![build][build_badge]][build_url]
[![lint][lint_badge]][lint_url]
[![tests][tests_badge]][tests_url]
[![license][licence_badge]][licence_url]
[![codecov][codecov_badge]][codecov_url]
[![readthedocs][readthedocs_badge]][readthedocs_url]
[![pypi][pypi_badge]][pypi_url]
[![downloads][pepy_badge]][pepy_url]
[![build automation: yam][yam_badge]][yam_url]
[![Lint: ruff][ruff_badge]][ruff_url]

`pickle-secure` is a wrapper around pickle that creates encrypted
pickles. `pickle-secure` offers a similar API as the built-in pickle.

## Installation

`pickle-secure` requires Python 3.11 or higher.

Using [uv]:

```console
$ uv pip install pickle-secure
```

Using `pip`:

```console
$ pip install pickle-secure
```

## Usage

`pickle_secure` mirrors the standard `pickle` API (`dumps`, `loads`, `dump`,
`load`, `Pickler`, and `Unpickler`), with a required `key` parameter. Pass
`key` as a keyword argument (`key=...`), because it is keyword-only on
`dumps`, `dump`, `loads`, `Pickler`, and `Unpickler`.

### Serialize to and from `bytes`

```python
import pickle_secure

data = {"user": "alice", "roles": ["admin", "editor"]}
key = "strong password"

token = pickle_secure.dumps(data, key=key)
restored = pickle_secure.loads(token, key=key)
assert restored == data
```

### Serialize to and from a file

```python
from pathlib import Path

import pickle_secure

data = {"user": "alice", "roles": ["admin", "editor"]}
key = "strong password"
path = Path("secret.pickle")

with path.open("wb") as file:
    pickle_secure.dump(data, file, key=key)

with path.open("rb") as file:
    restored = pickle_secure.load(file, key=key)

assert restored == data
```

### Using `Pickler` and `Unpickler`

```python
from pathlib import Path

import pickle_secure

data = {123, "hello", None}
key = "strong password"
path = Path("secret.pickle")

with path.open("wb") as file:
    pickle_secure.Pickler(file, key=key).dump(data)

with path.open("rb") as file:
    restored = pickle_secure.Unpickler(file, key=key).load()

assert restored == data
```

### Handling a wrong key

Decryption uses Fernet (`cryptography.fernet.Fernet`) with a PBKDF2-HMAC-SHA256
key derived from `key` and a random 16-byte salt. Passing the wrong key (or
corrupted/truncated bytes) raises `cryptography.fernet.InvalidToken`:

```python
from cryptography.fernet import InvalidToken

import pickle_secure

token = pickle_secure.dumps({"secret": 42}, key="strong password")

try:
    pickle_secure.loads(token, key="wrong password")
except InvalidToken:
    print("Invalid key or corrupted data")
```

## Links

- [Documentation]
- [Changelog]

[build_badge]: https://github.com/spapanik/pickle-secure/actions/workflows/build.yml/badge.svg
[build_url]: https://github.com/spapanik/pickle-secure/actions/workflows/build.yml
[lint_badge]: https://github.com/spapanik/pickle-secure/actions/workflows/lint.yml/badge.svg
[lint_url]: https://github.com/spapanik/pickle-secure/actions/workflows/lint.yml
[tests_badge]: https://github.com/spapanik/pickle-secure/actions/workflows/tests.yml/badge.svg
[tests_url]: https://github.com/spapanik/pickle-secure/actions/workflows/tests.yml
[licence_badge]: https://img.shields.io/pypi/l/pickle-secure
[licence_url]: https://pickle-secure.readthedocs.io/en/stable/LICENSE/
[codecov_badge]: https://codecov.io/github/spapanik/pickle-secure/graph/badge.svg?token=Q20F84BW72
[codecov_url]: https://codecov.io/github/spapanik/pickle-secure
[readthedocs_badge]: https://app.readthedocs.org/projects/pickle-secure/badge/?version=latest
[readthedocs_url]: https://pickle-secure.readthedocs.io/en/latest/
[pypi_badge]: https://img.shields.io/pypi/v/pickle-secure
[pypi_url]: https://pypi.org/project/pickle-secure
[pepy_badge]: https://pepy.tech/badge/pickle-secure
[pepy_url]: https://pepy.tech/project/pickle-secure
[yam_badge]: https://img.shields.io/badge/build%20automation-yamk-success
[yam_url]: https://github.com/spapanik/yamk
[ruff_badge]: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v1.json
[ruff_url]: https://github.com/charliermarsh/ruff
[Documentation]: https://pickle-secure.readthedocs.io/en/stable/
[Changelog]: https://pickle-secure.readthedocs.io/en/stable/CHANGELOG/
[uv]: https://github.com/astral-sh/uv
