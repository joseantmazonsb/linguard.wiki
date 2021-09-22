The following sections will guide you to set up the development environment of Linguard.

## Dependency management

[Poetry](https://python-poetry.org/) is used to handle packaging and dependencies. You will need to install it before getting started to code:

```bash
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python3 -
```

Then, you will need to check out the repository and install the python requirements:

```bash
git clone https://github.com/joseantmazonsb/linguard.git
cd linguard
poetry config virtualenvs.in-project true
poetry install
```

## Testing

[PyTest](https://docs.pytest.org/en/6.2.x) and [Coverage](https://coverage.readthedocs.io/en/coverage-5.5) are used to test Linguard and generate coverage reports, which are uploaded to [Codecov](https://about.codecov.io).

## Building

To build Linguard you may use the `build.sh` script, which automatically generates a dist folder containing a compressed file with all you need to publish a release.

## CI/CD

Github Workflows are used to implement a CI/CD pipeline. When code is pushed to any branch, it will be automatically tested to ensure everything is working properly.