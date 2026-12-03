# CWL to PlantUML

`cwl2puml` converts Common Workflow Language (CWL) workflows into PlantUML
source and optionally PNG or SVG images. Use it through the transpiler-mate
command-line runtime or directly from Python. Python 3.11 or later is required.

!!! important "Python version support"

    Starting with version 0.50.0, Python 3.10 support has been removed because it has
    reached end of life (EOL). Python 3.15 is now supported.

Choose a starting point according to what you need:

| Your goal | Documentation |
| --- | --- |
| Learn by creating a diagram | [Tutorial: your first diagram](tutorials/first-diagram.md) |
| Explore the five workflow diagram types | [Tutorial: example notebook](tutorials/examples.ipynb) |
| Convert an existing workflow or render images | [How-to: use the command line](how-to/convert-workflows.md) |
| Integrate conversion into Python | [How-to: render with Python](how-to/use-python.md) |
| Upgrade from the former standalone command | [How-to: migrate the CLI](how-to/migrate-cli.md) |
| Look up options, defaults, and output files | [Reference: command-line plugin](reference/plugin.md) |
| Look up Python interfaces | [Reference: Python API](reference/api.md) |
| Understand diagram types and conversion responsibilities | [Explanation: how conversion works](explanation/conversion.md) |

These sections follow [Diátaxis](https://diataxis.fr/): tutorials support learning,
how-to guides address tasks, reference describes interfaces, and explanation
provides context.
