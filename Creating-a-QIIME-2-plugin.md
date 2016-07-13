*This document is a work in progress. A complete draft will be available in time for the alpha release (scheduled for 7/15/2016). This document may be incomplete and/or incorrect until this note is removed, so we recommend waiting until after the alpha release before trying to create a QIIME 2 plugin.*

Creating a QIIME 2 plugin allows you to provide microbiome analysis functionality to QIIME 2 users. A plugin can be a standalone software project, or you can make a few small additions to your existing software project to make it a QIIME 2 plugin. Creating a single QIIME 2 plugin will make your functionality accessible through any QIIME 2 interface, including [[QIIME-Studio]] (a graphical user interface), [q2cli](https://github.com/qiime2/q2cli) (a QIIME 2 command line interface), and the [[Artifact-API]] (ideal for interactive use, for example in [Jupyter Notebooks](http://jupyter.org)).

# Overview

There are several high-level steps to creating a QIIME 2 plugin:

1. A QIIME 2 plugin must define one or more Python 3 functions that will be accessible through QIIME. The plugin must be a Python package that can be installed with ``setuptools``.
2. The plugin must then instantiate a ``qiime.plugin.Plugin`` object and define some information including the name of the plugin and its URL. In the plugin package's ``setup.py`` file, this instance will be defined as an entry point.
3. The plugin must then register its functions as QIIME 2 ``Action``s, which will be accessible to users through any of the QIIME 2 interfaces.
4. Optionally, the plugin should be distributed through [Anaconda](https://anaconda.org/), as that will simplify its installation for QIIME 2 users (since that is the supported mechanism for installing QIIME 2).

These steps are covered in detail in this document.

Writing a simple QIIME 2 plugin should be a very straight-forward process. For example, the [``q2-emperor``](https://github.com/qiime2/q2-emperor) plugin, which connects [Emperor](https://github.com/biocore/emperor) to QIIME 2, is written in only around 100 lines of code. It is a standalone plugin that defines how and which functionality in Emperor should be accessible through QIIME 2. Plugins will vary in their complexity. For example, a plugin that defines a lot of new functionality would likely be quite a bit bigger. [``q2-diversity``](https://github.com/qiime2/q2-diversity) is a good example of this. Unlike ``q2-emperor``, there is some specific functionality (and associated unit tests) defined in this project, and it depends on several other Python 3 compatible libraries.

Before starting to write a plugin, you should [install QIIME 2 and some plugins](https://github.com/qiime2/qiime2/wiki/Installing-and-using-QIIME-2) to familiarize yourself with the system and to provide a means for testing your plugin.

The discussion below will refer to the [``q2-diversity``](https://github.com/qiime2/q2-diversity) plugin for examples. This plugin will serve as a good reference as you define your own QIIME 2 plugins. If you have questions related to plugin development, please post to the [QIIME 2 issue tracker](https://github.com/qiime2/qiime2/issues).

# Creating a plugin

## Define functionality

QIIME 2 users will access your functionality as QIIME 2 ``Actions``. These ``Actions`` can be either ``Method``s and/or ``Visualizer``s. A ``Method`` is an operation that takes some combination of ``Artifact``s and ``Parameter``s as input, and produces one or more ``Artifact``s as output. These output ``Artifact``s could subsequently be used as input to other QIIME 2 ``Method``s or ``Visualizer``s. A ``Visualizer`` is an operation that takes some combination of ``Artifact``s and ``Parameter``s as input, and produces exactly one ``Visualization`` as output. Output ``Visualization``s, by definition, cannot be used as input to other QIIME 2 ``Method``s or ``Visualizer``s. ``Method``s therefore can produce intermediate or terminal output in a QIIME analysis, while ``Visualizer``s can only create terminal output.

This section will describe how to define Python 3 functions that can be converted to QIIME 2 ``Method``s or ``Visualizer``s. These functions can be defined anywhere in your project (QIIME doesn't put restrictions on how your plugin package is structured).

### Create a function that will be registered as a ``Method``

A function that can be registered as a ``Method`` will have a Python 3 API, and the inputs and outputs for that function will be annotated with their data types using [mypy syntax](http://mypy-lang.org/) (mypy annotation does not impact functionality though the syntax is new to Python 3, so these can be added to existing functions in your Python 3 software project). An example is [``q2_diversity.beta_phylogenetic``](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/_beta.py#L28), which takes a ``biom.Table``, an ``skbio.TreeNode`` and a ``str`` as input, and produces an ``skbio.DistanceMatrix`` as output. The signature for this function is:

```python
def beta_phylogenetic(table: biom.Table, phylogeny: skbio.TreeNode,
                      metric: str)-> skbio.DistanceMatrix:
```

As far as QIIME is concerned, it doesn't matter what happens inside this function (as long as it adheres to the contract defined by the signature regarding the input and output types). For example, [``q2_diversity.beta_phylogenetic``](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/_beta.py#L28) is making some calls to the ``skbio`` and ``biom`` APIs, but it could be doing anything, including making system calls (if your plugin is wrapping a command line application), calling an R library, etc.

### Create a function that will be registered as a ``Visualizer``

Defining a function that can be registered as a ``Visualizer`` is very similar to defining one that can be registered as a ``Method`` with a few additional requirements.

First, the first parameter to this function must be ``output_dir``. This parameter should be annotated with type ``str``.

Next, at least one ``index.*`` file must be written to ``output_dir`` by the function. This index file will provide the starting point for your users to explore the ``Visualization`` object that is generated by the ``Visualizer``. Index files with different extensions can be created by the function (e.g., ``index.html``, ``index.tsv``, ``index.js``, ``index.alt.html``), but at least one must be created. You can write whatever files you want to ``output_dir``, including tables, graphics, and textual descriptions of the results, but you should expect that your users will want to find those files through your index file(s). If your function does create many different files, an ``index.html`` containing links to those files could is likely to be helpful.

Finally, the function cannot return anything, and its return type should be annotated as ``None``.

[``q2_diversity.alpha_compare``](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/_alpha.py#L69) is an example of a function that can be registered as a ``Visualizer``. In addition to it's ``output_dir``, it takes alpha diversity results in a ``pandas.Series`` and sample metadata in a ``qiime.MetadataCategory`` and creates several different files (figures and tables) that are linked and/or presented in an ``index.html`` file. The signature of this function is:

```python
def alpha_compare(output_dir: str, alpha_diversity: pd.Series,
                  metadata: qiime.MetadataCategory) -> None:
```

## Instantiating a plugin

The next step is to instantiate a QIIME 2 ``Plugin`` object. This might look like the following:

```python
from qiime.plugin import Plugin
import q2_diversity

plugin = Plugin(
    name='diversity',
    version=q2_diversity.__version__,
    website='https://github.com/qiime2/q2-diversity',
    package='q2_diversity'
)
```

This will provide QIIME with essential information about your ``Plugin``.

The ``name`` parameter is the name that users will use to access your plugin from within different QIIME 2 interfaces. It should be a "command line friendly" name, so should not contain spaces or punctuation. (Avoiding uppercase characters and using dashes (``-``) instead of underscores (``_``) are preferable in the plugin ``name``, but not required).

``version`` should be the version number of your package (the same that is used in its ``setup.py``).

``website`` should be the page where you'd like end users to refer for more information about your package.

``package`` should be Python's name for the library.

This can happen anywhere in your project, but by convention this will be done in a file called ``plugin_setup.py``. For an example, see [``q2_diversity/plugin_setup.py``](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/plugin_setup.py).

## Registering an ``Action``

Once you have functions that you'd like to register as ``Actions`` (i.e., either ``Methods`` or ``Visualizers``), and you've instantiated your ``Plugin`` object, you are ready to register those functions. This will likely be done in the file where the ``Plugin`` object was instantiated, as it will use that instance (which will be referred to as ``plugin`` in the following examples).

### Registering a ``Method``

First we'll register a ``Method`` by calling ``plugin.methods.register_function`` as follows:

```python
from q2_types import (FeatureTable, Frequency, Phylogeny,
                      DistanceMatrix)
from qiime.plugin import Str, Properties, MetadataCategory

import q2_diversity
import q2_diversity._beta as beta

plugin.methods.register_function(
    function=q2_diversity.beta_phylogenetic,
    inputs={'table': FeatureTable[Frequency],
            'phylogeny': Phylogeny},
    parameters={'metric': Str % Choices(beta.phylogenetic_metrics())},
    outputs=[('distance_matrix', DistanceMatrix % Properties('phylogenetic'))],
    name='Beta diversity (phylogenetic)',
    description=("Computes a user-specified phylogenetic beta diversity metric"
                 " for all pairs of samples in a feature table.")
)
```

The values being provided are:

``function``: The function to be registered as a method.

``inputs``: A dictionary indicating the parameter name and its *semantic type*, for each input ``Artifact``. These semantic types differ from the data types that you provided in your ``mypy`` annotation of the input, as semantic types describe the data, where the data types indicate the structure of the data. The currently available semantic types are listed in [[Semantic-types]], along with a discussion of the motivation for defining sematic types. In the example above we're indicating that the ``table`` parameter must be a ``FeatureTable`` of ``Frequency`` (or counts), and that the ``phylogeny`` parameter must be a ``Phylogeny``.  Notice that the keys in ``inputs`` map directly to the parameter names in ``q2_diversity.beta_phylogenetic``.

``parameters``: A dictionary indicating the parameter name and its *semantic type*, for each input ``Parameter``. These parameters are primitive values (i.e., non-``Artifacts``). In the example above, we're indicating that the ``metric`` should be a string from a specific set (in this case, the set of known phylogenetic beta diversity metrics).

``outputs``: A list of tuples indicating each output name and its semantic type.

``name``: A human-readable name for the ``Method``. This may be presented to users in interfaces.

``description``: A human-readable description of the ``Method``. This may be presented to users in interfaces.

### Registering a ``Visualizer``

Registering ``Visualizer``s is the same as registering ``Method``s, with two exceptions.

First, you call ``plugin.visualizers.register_function`` to register a ``Visualizer``.

Next, you do not provide ``outputs`` when making this call, as ``Visualizer``s, by definition, do not return anything (they only write to ``output_dir``). Since ``output_dir`` is a required parameter, you do not include this in the ``parameters`` list (it would be the same for every ``Visualizer`` that was ever registered, so it is added automatically).

Registering ``q2_diversity.alpha_compare`` as a ``Visualizer`` looks like the following:

```python
plugin.visualizers.register_function(
    function=q2_diversity.alpha_compare,
    inputs={'alpha_diversity': AlphaDiversity},
    parameters={'metadata': MetadataCategory},
    name='Alpha diversity comparisons',
    description=("Visually and statistically compare groups of alpha diversity"
                 " values.")
)
```

## Defining your plugin object as an entry point

Finally, you need to tell QIIME where to find your instantiated ``Plugin`` object. This is done by defining it as an ``entry_point`` in your project's ``setup.py`` file. In ``q2-diversity``, this is done as follows:

```python
setup(
    name="q2-diversity",
    # TODO stop duplicating version string
    version="0.0.0-dev",
    packages=find_packages(),
    install_requires=['q2-feature-table', 'scikit-bio', 'qiime >= 2.0.0',
                      'q2-types', 'seaborn', 'statsmodels', 'scipy',
                      'numpy', 'pandas', 'biom-format >= 2.1.5, < 2.2.0'],
    package_data={'q2_diversity': ['markdown/*md']},
    author="Greg Caporaso",
    author_email="gregcaporaso@gmail.com",
    description="Core diversity analyses.",
    license="BSD",
    url="http://www.qiime.org",
    entry_points={
        'qiime.plugin': ['q2-diversity=q2_diversity.plugin_setup:plugin']
    }
)
```

The parameter you care about here is the ``entry_points`` dictionary. The relevant key in this dictionary will always be ``'qiime.plugin'``, and the value will be a single element list containing a string formatted as ``<package-name>=<import-path>:<instance-name>``. ``<package-name>`` is the name of the package (matching the value passed for ``name`` in this call to ``setup``); ``<import-path>`` is the import path for the ``Plugin`` instance you created above; and ``<instance-name>`` is the name for the ``Plugin`` instance you created above.

# Example plugins
* [q2-emperor](https://github.com/qiime2/q2-emperor): This is a simple plugin that is defined as a stand-alone package. It provides QIIME 2 access to functionality defined in [Emperor](https://github.com/biocore/emperor).
* [q2-diversity](https://github.com/qiime2/q2-diversity): This is a more complex plugin, where the plugin is defined in the same package as the functionality that it's providing access to.
