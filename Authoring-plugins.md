## Reference

- Take a look at [fichub-cli-metadata](https://github.com/fichub-cli-contrib/fichub-cli-metadata) to see how to implement a plugin. 

## App directory structure

.<br>
├── fichub_cli_[plugin_name]<br>
│   ├── cli.py<br>
│   └──__init__.py<br>
├── LICENSE.txt<br>
├── pyproject.toml<br>
├── README.md<br>
├── requirements_dev.txt<br>
├── requirements_prod.txt<br>
├── setup.cfg<br>
└── setup.py<br><br>

## Notes

- As seen in the above directory structure, an app directory that starts with `fichub_cli_` needs to be created i.e. `fichub_cli_[plugin_name]` in the root directory as shown in the [reference plugin](#reference) and the package name in `setup.py` also needs to be in `fichub_cli_[plugin_name]` format as the plugins are discovered using [naming conventions.](https://packaging.python.org/en/latest/guides/creating-and-discovering-plugins/#using-naming-convention)

- As shown in the `fichub_cli_[plugin_name]/cli.py` file, create a typer `app` and make a `@app.callback()` for each command. Read the [Typer Docs](https://typer.tiangolo.com/) for more information on how to make a CLI.

- Add `from .cli import app` to the `fichub_cli_[plugin_name]/__init__.py` file.

- Add `fichub-cli` version to the "install_requires" parameter in the `setup.py`

- To reuse code from `fichub-cli` in your plugin, import using: `from fichub_cli.utils.processing import check_url`

- Ask the project maintainer for help if you run into any problems by creating a [discussion](https://github.com/FicHub/fichub-cli/discussions) or contacting them directly if necessary.