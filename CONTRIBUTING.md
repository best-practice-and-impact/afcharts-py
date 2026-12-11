# Contributing to This Project

Thank you for considering contributing to this project! We welcome contributions from the community and are grateful for your support.

## Who can contribute

Anyone can [create an issue](#reporting-issues) to report a bug or suggest a feature.

To create a pull request, you must first be added as a collaborator. For copyright and security reasons, **access will only be granted to current UK civil servants**. To request write access, email [nick.henden@ukhsa.gov.uk](mailto:nick.henden@ukhsa.gov.uk) from your work email address and include your GitHub username.

`afcharts-py` is maintained by the [Presentation Champions Python tools group](https://analysisfunction.civilservice.gov.uk/government-statistical-service-and-statistician-group/champion-networks/presentation-champions/#data-visualisation-tools-python). To join the group and receive invites to our quarterly meetings, use the same email address.

## Before you make a change

All changes should be associated with a GitHub Issue. If an issue doesn't already exist, create one by following the steps in [Reporting Issues](#reporting-issues).

Please discuss the change you wish to make with the owners, via the GitHub Issue, before making it.

## Community Guidelines

- Be respectful and inclusive in all interactions.
- Provide constructive feedback and be open to receiving it.
- Help others in the community when possible.
- Follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/).

## Reporting Issues

If you find a bug or have a feature request, please open an issue on GitHub. When reporting an issue, please include:

- A clear and descriptive title
- A detailed description of the problem or suggestion
- Steps to reproduce the issue (if applicable)
- Any relevant logs, screenshots, or code snippets

## Code style

- We follow [Python style guide - The GDS Way](https://gds-way.digital.cabinet-office.gov.uk/manuals/programming-languages/python/python.html#python-style-guide)
- Use meaningful variable and function names.
- We name variables using few nouns in lowercase, e.g. `mapping_names`
or `increment`.
- We name functions using verbs in lowercase, e.g. `map_variables_to_names` or
`change_values`.
- Follow PEP 8 style guidelines for Python code.
- Write clear, concise, and well-documented code. Include comments where necessary to explain complex logic.
- We use the [Google](https://google.github.io/styleguide/pyguide.html#383-functions-and-methods)
format for documenting features using docstrings.

## Data visualisation best practice
- Where possible, all `afcharts` functionality and cookbook guidance must align with official [Government Analysis Function data visualisation guidance](https://analysisfunction.civilservice.gov.uk/policy-store/?keyword=&area=data-visualisation)
- If official guidance does not exist for a topic, it must be discussed with the package owners via GitHub Issues, email, or any other method before changes are made.


## Submitting Pull Requests

Pull requests can only be created by collaborators (see [Who can contribute](#who-can-contribute)), and each should be linked to a GitHub Issue. To submit a pull request:

1. Branch from the `dev` branch.
2. Ensure your code follows the coding standards outlined below.
3. Update the README.md and other documentation as appropriate.
4. Write or update tests as needed in the `tests/` folder.
5. Ensure all tests pass.
6. Ensure all pre-commit checks pass. See the instructions for installing and using pre-commit below.
7. Once you are ready for review please open a pull request to the
`dev` branch with a link to the GitHub Issue, a clear description of your changes, and a title following the conventional-commit format (see below).
8. You may merge the Pull Request into dev once it has been approved by at least one maintainer.

### Conventional commit PR titles

When you raise a pull request (PR), please ensure the PR title follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#specification) format (see [guidance gist](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13#examples)).

The `PR Conventional Commit Semantic Title Check` github workflow check will fail at the bottom of your PR if the title doesn't meet the requirements.

Using conventional commit commit PR titles just involves structuring your title in the format:
`<type>(<optional scope>): <description>`
where:

- `<type>` is one of the specific phases given below describing the type of change
- `(<optional scope>)` provides additional contextual information about the area of the codebase affected. If omitted also leave out the brackets.
- `<description>` contains a concise description of the change (in the imperative, present tense: "change" not "changed" nor "changes").

#### Common change types

- Changes relevant to the API or UI:
  - `feat` Commits that add, adjust or remove a new feature to the codebase
  - `fix` Commits that fix a codebase bug of a preceded `feat` commit
  - `test` Commits that add missing tests or correct existing ones
  - `docs` Commits that exclusively affect documentation
  - `style` Commits that address code style (e.g., white-space, formatting, missing semi-colons) and do not affect application behaviour
  - `refactor` Commits that rewrite or restructure code without altering codebase behaviour
  - `build` Commits that affect build-related components such as build tools, dependencies, project version, CI/CD pipelines, ...
  - `chore` Miscellaneous commits e.g. modifying `.gitignore`, ...

## Basic folder structure

```plaintext
afcharts-py/
│
├── .github/                            # Github templates and workflows
│
├── docs/
│   ├── images/                         # Image files
│   └── cookbook/
│       ├── _quarto.yml
│       ├── index.qmd
│       ├── 01-getting-started.qmd
│       ├── 02-matplotlib-usage.qmd
│       ├── 03-plotly-usage.qmd
│       └── 04-colour-palettes.qmd
│
├── src/
│   └── afcharts/                       # Main package folder
│       ├── __init__.py
│       ├── pio_template.py             # Plotly template
│       ├── afcharts.mplstyle           # Matplotlib stylesheet
|
├── tests/                              # Unit tests
│
├── README.md
├── CONTRIBUTING.md
├── LICENSE.md
├── pyproject.toml
├── .gitignore
└── .pre-commit-config.yaml
```


## Development setup

### Installing the `afcharts` package

Developers should install `afcharts` in editable mode so that changes to the code will take effect without reinstalling the package. This can be done with either `pip` or `uv`.

#### Installing with pip

First, set up a python virtual environment using your preferred tool (e.g. `venv`, `conda`, `uv` etc.).

The package can be installed in developer (editable) mode from the root directory of the repository with:

```bash
pip install -e . --group dev --group test --group docs
```


#### Installing with `uv`

[`uv`](https://docs.astral.sh/uv/) is a powerful python package and virtual environment management tool that can be used as a stand in replacement for `pip`. It can be installed with `python -m pip install uv`. Familiar `pip` commands can be run with `uv pip <pip command>` e.g. `uv pip install matplotlib`, `uv pip list`.

To create a virtual environment (in `./.venv`), install the recommended version of python and install the `afcharts` package and all it's dependencies run:

```bash
uv sync
```

Activate the virtual environment on linux with

```bash
source .venv/bin/activate
```

or on Windows with

```bash
.venv\Scripts\activate
```

This should display `(afcharts)` at the start of your terminal prompt, showing the venv is active.

`afcharts` will be installed in editable mode (like `pip install -e .`) so that changes to the code will take effect without reinstalling the package.


### Installing pre-commit hooks

<details>
Pre-commit hooks (configured in `.pre-commit-config.yaml`) run automated checks against your changes whenever you commit code. This will:

- Format your code according to agreed formatting guidelines.
- Check for common coding mistakes or deviations from best practices

Pre-commit is installed as a dev dependency with afcharts. However, to activate the pre-commit hooks you must run (you only have to do this once):

```bash
pre-commit install
```

You can test it on demand by running the following command:

```bash
pre-commit run --all-files
```

Now, whenever you try to make a commit, the pre-commit hooks will run to lint and format the staged files.
If your files are formatted or auto-fixed, stage (`git add .`) the automated formatting corrections and try committing again. If there are linting errors you may
need to manually resolve these before committing again.

</details>

### Ruff

<details>
Ruff is installed as a dev dependency with afcharts.

Pre-commit and GitHub Actions automatically enforce Ruff linting rules. You can also run Ruff manually with these commands:

```python
ruff check                  # Lint files in the current directory.
ruff check --fix            # Lint files in the current directory and fix any fixable errors.
ruff check path/to/code/    # Lint files in `path/to/code`.
```

If you are using VS Code, it is recommended to install the Ruff extension to highlight Ruff linting issues in the editor. You may also want to change your default Python formatter to Ruff to reduce style conflicts:

```plain
# Open the preferences
'Ctrl+,'

Search for '@lang:python Default Formatter' and change it to 'ruff'
```

</details>

### Testing

To test your installation, run `pytest` to confirm all unit tests pass successfully in your environment:

```bash
pytest
```

See [docs/pytest_intro.md](docs/pytest_intro.md) for guidance on adding unit tests with `pytest`.

### Quarto Cookbook

The afcharts cookbook is a Quarto book. Install Quarto following [Get Started (quarto.org)](https://quarto.org/docs/get-started/). 

To render the cookbook locally (requires Quarto to be installed):

```bash
quarto preview ./docs/cookbook/
```

This should open a browser showing the rendered cookbook.

## Release process

To publish a new version of **afcharts** to PyPI, follow the steps in the [Release Guide](./docs/release-guide.md).