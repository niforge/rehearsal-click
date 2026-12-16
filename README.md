<div align="center"><img src="https://raw.githubusercontent.com/pallets/click/refs/heads/stable/docs/_static/click-name.svg" alt="" height="150"></div>

# Click

Click is a Python package for creating beautiful command line interfaces
in a composable way with as little code as necessary. It's the "Command
Line Interface Creation Kit". It's highly configurable but comes with
sensible defaults out of the box.

Click supports the Python versions listed in `requires-python` in
`pyproject.toml`.

See `CHANGES.md` for what changed in each release.

It aims to make the process of writing command line tools quick and fun
while also preventing any frustration caused by the inability to
implement an intended CLI API.

Click in three points:

-   Arbitrary nesting of commands
-   Automatic help page generation
-   Supports lazy loading of subcommands at runtime


## A Simple Example

```python
import click

@click.command()
@click.option("--count", default=1, help="Number of greetings.")
@click.option("--name", prompt="Your name", help="The person to greet.")
def hello(count, name):
    """Simple program that greets NAME for a total of COUNT times."""
    for _ in range(count):
        click.echo(f"Hello, {name}!")

if __name__ == '__main__':
    hello()
```

```
$ python hello.py --count=3
Your name: Click
Hello, Click!
Hello, Click!
Hello, Click!
```


## Running the tests

Run the test suite with uv: `uv run pytest`.
The `tests` dependency group is installed by default with uv.


## Getting help

Read the [documentation](https://click.palletsprojects.com/) for guides
and the API reference. For questions, ask in the Pallets
[Discord chat](https://discord.gg/pallets). To report a bug or request a
feature, open an issue on the
[issue tracker](https://github.com/pallets/click/issues/).


## Supported Python versions

Click supports Python 3.11 and newer, as set by
`requires-python = ">=3.11"` in `pyproject.toml`.


## Shell completion

Shell completion is documented in [docs/shell-completion.md](docs/shell-completion.md).


## Donate

The Pallets organization develops and supports Click and other popular
packages. In order to grow the community of contributors and users, and
allow the maintainers to devote more time to the projects, [please
donate today][].

[please donate today]: https://palletsprojects.com/donate

## Contributing

See our [detailed contributing documentation][contrib] for many ways to
contribute, including reporting issues, requesting features, asking or answering
questions, and making PRs.

[contrib]: https://palletsprojects.com/contributing/

Changes to this repository come through Forthway, which takes each issue labelled `ready` to a pull request; its settings are in `.factory/profile.yaml`.


## Links

-   Changes: [CHANGES.md](CHANGES.md)
