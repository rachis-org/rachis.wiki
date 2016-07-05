*This document is a work in progress. A complete draft will be available in time for the alpha release (due by 7/15/2016). This document may be incomplete and/or incorrect until this note is removed, so we recommend waiting until after the alpha release before trying to define a QIIME 2 plugin.*

Creating a QIIME 2 plugin allows you to provide microbiome analysis functionality to QIIME 2 users and developers. A plugin can be a standalone project, or you can make a few small additions to your existing project to make it usable as a QIIME 2 plugin. By creating a QIIME 2 plugin, you'll make your functionality accessible to users of QIIME 2 through whichever interface they choose to use, including [QIIME studio](https://github.com/qiime2/qiime-studio) (a graphical user interface), the [QIIME2 command line interface](https://github.com/qiime2/q2cli), and the *Artifact API* (ideal, for example, for use in Jupyter Notebooks). 

# Overview

A QIIME 2 plugin must define a Python 3 compatible API (it's ok if this is Python 2/3 compatible, but QIIME will only ever use it through Python 3). It then will depend on QIIME 2, and instantiate a QIIME 2 ``Plugin`` object, which will serve as the entry point for QIIME 2 into the plugin. You can then register *methods* and *visualizations*, which will be accessible to your users through QIIME 2. Finally, we recommend that you make your plugin installable using Anaconda, as that will simplify its installation for your users since that is the supported mechanism for installing QIIME 2. 

Writing a simple QIIME 2 plugin can be a very straight-forward process. For example, the [q2-emperor](https://github.com/qiime2/q2-emperor) plugin, which connects [Emperor](https://github.com/qiime2/q2-emperor) to QIIME 2, is written in only around 100 lines of code. It is a standalone plugin, whose job is to provide a translation layer between the two tools. Plugins will vary in their complexity. For example, a plugin that defines and provides a lot of new functionality would likely be quite a bit bigger. [q2-diversity](https://github.com/qiime2/q2-diversity) is a good example of this. Unlike q2-emperor, there is some specific functionality that is defined in this project, and it depends on several other Python 3 compatible libraries. 

Before starting to write a plugin, you should [install QIIME 2 and some plugins](https://github.com/qiime2/qiime2/wiki/Installing-and-using-QIIME-2) to familiarize yourself with the system and to provide a means for testing your plugin. 

# Creating a plugin

## Define functionality

QIIME 2 users will access your functionality as *methods* and/or *visualizers*. A *method* is an operation that takes some combination of artifacts and parameters as input, and produces one or more artifacts as output. These output artifacts could subsequently be used as input to other QIIME 2 methods or visualizers. A *visualizer* is an operation that takes some combination of artifacts and parameters as input, and produces exactly one *visualization* as output. Output visualizations, by definition, cannot be used as input to other QIIME 2 methods or visualizers. Methods therefore can produce intermediate or terminal output in a QIIME pipeline, while visualizers can only create terminal output. 

### Create a function that will be used as a method

### Create a function that will be used as a visualizer

## Instantiating a plugin

## Registering functions

### Registering methods

### Registering visualizers

## Defining your plugin object as an entry point

# Example plugins
* [q2-emperor](https://github.com/qiime2/q2-emperor): This is a simple plugin that is defined as a stand-alone package. It provides QIIME 2 access to functionality defined in [Emperor](https://github.com/biocore/emperor).
* [q2-diversity](https://github.com/qiime2/q2-diversity): This is a more complex plugin, where the plugin is defined in the same package as the functionality that it's providing access to. 