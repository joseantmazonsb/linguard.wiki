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

## Configuration files

You'll probably want to copy and customize the `linguard.sample.yaml` file. That's fine, but don't forget to specify the path to your custom configuration file when running Linguard.

Moreover, you'll need to generate a `version.yaml` file and place it whenever your configuration file expects it to be. To obtain this file in the project's root folder, just run the script `gen_version_file.sh`.

As for the `uwsgi.yaml` file, you may as well customize it, just make sure it uses the paths you want it to use.

## Testing

[PyTest](https://docs.pytest.org/en/6.2.x) and [Coverage](https://coverage.readthedocs.io/en/coverage-5.5) are used to test Linguard and generate coverage reports, which are uploaded to [Codecov](https://about.codecov.io).

## Building

To build Linguard you may use the `build.sh` script, which automatically generates a dist folder containing a compressed file with all you need to publish a release.

## CI/CD

Github Workflows are used to implement a CI/CD pipeline. When code is pushed to any branch, it will be automatically tested to ensure everything is working properly.

## Common issues

### I don't have a version.yaml file

Run `gen_version_file.sh` and place the generated `version.yaml` whenever you need it.

### Linguard is using the sample configuration file instead of my own configuration file

Make sure you are running Linguard with the proper arguments. Probably you just edited your configuration file and forgot to update the arguments you're passing to Linguard.