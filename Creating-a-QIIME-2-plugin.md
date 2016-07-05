*This document is a work in progress. A complete draft will be available in time for the alpha release (due by 7/15/2016). This document may be incomplete and/or incorrect until this note is removed, so we recommend waiting until after the alpha release before trying to define a QIIME 2 plugin.*

Creating a QIIME 2 plugin allows you to provide microbiome analysis functionality to QIIME 2 users and developers. A plugin can be a standalone project, or you can make a few small additions to your existing project to make it usable as a QIIME 2 plugin. By creating a QIIME 2 plugin, you'll make your functionality accessible to users of QIIME 2 through whichever interface they choose to use, including [QIIME studio](https://github.com/qiime2/qiime-studio) (a graphical user interface), the [QIIME2 command line interface](https://github.com/qiime2/q2cli), and the *Artifact API* (ideal, for example, for use in Jupyter Notebooks). 

# Overview

A QIIME 2 plugin must define a Python 3 API (it's ok if this is Python 2/3 compatible, but QIIME will only ever use it through Python 3). It then will depend on QIIME 2, and instantiate a QIIME 2 ``Plugin`` object, which will serve as the entry point for QIIME 2 into the plugin. You can then register *methods* and *visualizations*, which will be accessible to your users through QIIME 2. Finally, we recommend that you make your plugin installable using Anaconda, as that will simplify its installation for your users since that is the supported mechanism for installing QIIME 2. 

Writing a simple QIIME 2 plugin can be a very straight-forward process. For example, the [q2-emperor](https://github.com/qiime2/q2-emperor) plugin, which connects [Emperor](https://github.com/qiime2/q2-emperor) to QIIME 2, is written in only around 100 lines of code. It is a standalone plugin, whose job is to provide a translation layer between the two tools. Plugins will vary in their complexity. For example, a plugin that defines and provides a lot of new functionality would likely be quite a bit bigger. [q2-diversity](https://github.com/qiime2/q2-diversity) is a good example of this. Unlike q2-emperor, there is some specific functionality that is defined in this project, and it depends on several other Python 3 compatible libraries. 

Before starting to write a plugin, you should [install QIIME 2 and some plugins](https://github.com/qiime2/qiime2/wiki/Installing-and-using-QIIME-2) to familiarize yourself with the system and to provide a means for testing your plugin. 

# Creating a plugin

## Define functionality

QIIME 2 users will access your functionality as QIIME 2 *methods* and/or *visualizers*. A *method* is an operation that takes some combination of artifacts and parameters as input, and produces one or more artifacts as output. These output artifacts could subsequently be used as input to other QIIME 2 methods or visualizers. A *visualizer* is an operation that takes some combination of artifacts and parameters as input, and produces exactly one *visualization* as output. Output visualizations, by definition, cannot be used as input to other QIIME 2 methods or visualizers. Methods therefore can produce intermediate or terminal output in a QIIME pipeline, while visualizers can only create terminal output. 

This section will describe how to define Python 3 functions that can be converted to QIIME 2 *methods* or *visualizations*. These functions can be defined anywhere in your project (QIIME doesn't put restrictions on how your plugin package is structured). 

### Create a function that will be used as a method

A function that can be used by QIIME 2 as a method will have a Python 3 API, and the inputs and outputs for that function will be annotated with their data types using [mypy syntax](http://mypy-lang.org/). mypy annotation does not impact functionality. An example is [``q2_diversity.beta_phylogenetic``](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/_beta.py#L28). You can see here that this function takes three inputs: ``table``, which is a ``biom.Table`` object; ``phylogeny``, which is an ``skbio.TreeNode`` object; and ``metric``, which is a Python string (i.e., ``str``). It produces one output: an ``skbio.DistanceMatrix`` object. These annotations are all that is needed for the moment.

As far as QIIME is concerned, it doesn't matter what happens inside this function. Here, it's making some calls to the ``skbio`` and ``biom`` APIs, but it could be doing anything, including making system calls (if your plugin is wrapping a command line application), calling an R library, etc. 

### Create a function that will be used as a visualizer

As noted above, a visualizer creates a visualization. A visualization is loosely defined: it is some file or file(s) containing terminal output, or output that cannot be used as an input to QIIME commands. This can be one or more graphics or tables, a textual description of data, etc. A visualizer will create one or more ``index.*`` files that provide the starting point for exploring a visualization. Different file extensions (e.g., ``.html``, ``.png``, ``.js``) may be preferred by different interfaces, but you're only required to define one. 

Defining a function that can be used as a QIIME 2 visualizer is very similar to defining one that can be used as a QIIME 2 method, with a few additional requirements. **First**, the first argument to this function must be ``output_dir``. This is the directory where all files needed for the visualization, including the index file(s), will be stored. This parameter should be annotated with type ``str``. **Next**, at least one ``index.*`` file must be written to ``output_dir`` by the function. You can write whatever files you want to ``output_dir``, including to any subdirectories you create, but you should expect that your users will want to find those files through your index file(s). If your visualization does create many different files, an ``index.html`` containing links to those files could is likely to be helpful. **Finally**, the function cannot return anything, as its return type should be annotated as ``None``. [``q2_diversity.alpha_compare``](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/_alpha.py#L69) is a good example of a visualizer that creates several different files (figures and tables) that are linked and/or presented in an ``index.html`` file. 

## Instantiating a plugin

The next step is to instantiate a QIIME 2 ``Plugin`` object. This might look like the following:

```python
from qiime.plugin import Plugin

plugin = Plugin(
    name='my-plugin',
    version='0.0.1',
    website='http://my-lab.my-university.edu/my-plugin',
    package='my_plugin'
)
```

This will provide QIIME with essential information about your ``Plugin``. The ``name`` parameter is the name that users will use to access your plugin from within different QIIME 2 interfaces. It should be a "command line friendly" name, so should not contain spaces (avoiding uppercase characters and using dashes instead of underscores are preferable but not required). ``version`` should be the version number of your package (the same that is used in its ``setup.py``), ``website`` should be the page where you'd like end users to refer for more information about your package, and ``package`` should be Python's name for the library (notice that here the ``-`` has been replaced with an ``_``, so it's a valid Python name). 

This is done [in ``q2_diversity.plugin_setup`` here](https://github.com/qiime2/q2-diversity/blob/786c88eec79542d957992308896b588740ea8b57/q2_diversity/plugin_setup.py#L18), but this can happen anywhere in your project. 

## Registering functions

### Registering methods

### Registering visualizers

## Defining your plugin object as an entry point

# Example plugins
* [q2-emperor](https://github.com/qiime2/q2-emperor): This is a simple plugin that is defined as a stand-alone package. It provides QIIME 2 access to functionality defined in [Emperor](https://github.com/biocore/emperor).
* [q2-diversity](https://github.com/qiime2/q2-diversity): This is a more complex plugin, where the plugin is defined in the same package as the functionality that it's providing access to. 