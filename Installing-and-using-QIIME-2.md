**Disclaimer:** *This wiki page is temporary documentation for QIIME 2 while we're in our pre-alpha-release development stage. These are primarily geared toward QIIME developers or users who are interested in experimenting with a pre-release version of QIIME 2. When we have our first official alpha release, these instructions will be available on the QIIME website, and will be much simpler. These instructions will currently will not work on Windows.*

This document describes how to install the QIIME 2 framework, some QIIME 2 interfaces, and some QIIME 2 plugins. It then illustrates how to use the system to do a basic analysis on test data files using two different interfaces. To run this demo, you'll want to install [Miniconda](http://conda.pydata.org/miniconda.html) if you don't already have it installed (this isn't a hard requirement, but will simplify installing and using QIIME 2 if you're not an experienced Python developer). 

# Create a working directory and download example QIIME 2 artifact files

Start by creating a directory to work in and changing to that directory:

```bash
mkdir qiime2-test
cd qiime2-test
```

Next, download these demo ``.qza`` (QIIME zipped artifact) files and Jupyter notebook config to that directory: 
 * [`feature-table-frequency.qza`](https://github.com/qiime2/q2-types/raw/master/q2_types/tests/data/feature-table-frequency.qza)
 * [`phylogeny.qza`](https://github.com/qiime2/q2-types/raw/master/q2_types/tests/data/phylogeny.qza)
 * [`q2-demo-sample-md.tsv`](https://dl.dropboxusercontent.com/u/2868868/q2-demo-sample-md.tsv)
 * [`jupyter_notebook_config.py`](https://github.com/qiime2/q2d3/raw/master/jupyter_notebook_config.py) (this file will not be necessary in the future)

# Install QIIME 2 framework and command line interface

First we'll install ``qiime``, which is the QIIME 2 framework, and ``q2cli``, which is the QIIME 2 command line interface, in a new Python 3 conda environment. Since there are not official releases of these packages yet, you can install the development versions as follows. *(The `setuptools` specification seems to be required due to an issue described [here](https://github.com/pypa/setuptools/issues/523).)*

```bash
conda create -n q2test python=3.5 jupyter scikit-bio 'setuptools<20.5.0' -c biocore
source activate q2test
# install qiime and q2cli
pip install https://github.com/qiime2/qiime2/archive/master.zip https://github.com/qiime2/q2cli/archive/master.zip
```

You can now run ``qiime --help`` to see the available commands. You can discover what plugins you currently have installed with ``qiime --plugins``.

```bash
qiime --help
qiime --plugins
qiime --version
```

There's not much to do without some plugins, so install the ``q2-types`` and ``q2-feature-table`` plugins and execute the ``qiime --plugins`` command again.

```bash
pip install https://github.com/qiime2/q2-types/archive/master.zip https://github.com/qiime2/q2-feature-table/archive/master.zip
qiime --plugins
```

All installed plugins will be listed here, so you should now see that you have two plugins installed.

If you call ``qiime --help`` again, you'll see that you now have two new commands available, corresponding to those plugins. To see what subcommands the ``q2-feature-table`` plugin defines, call it with ``--help``:

```bash
qiime feature-table --help
```

Install the ``q2-diversity`` plugin as well. You'll then have three plugins installed, as well as a couple more workflows.

```bash
pip install https://github.com/qiime2/q2-diversity/archive/master.zip
qiime --plugins
qiime diversity --help
```

Next you should try to run a command that actually does some work. ``qiime diversity feature_table_to_pcoa`` is a good one to try.

```bash
qiime diversity feature_table_to_pcoa --feature_table feature-table-frequency.qza --phylogeny phylogeny.qza --metric unweighted_unifrac --depth 50 --distance_matrix distance-matrix.qza --pcoa_results pcoa-results.qza
```

# q2d3: a prototype web/Jupyter interface

**IMPORTANT: this section of the tutorial is temporarily broken as we transition from the q2d3 prototype interface to [qiime-studio](https://github.com/qiime2/qiime-studio) for our alpha release. These instructions will not work, but are being left here to give a general idea of how the interface will look. We expect that this section will be updated by 7/1/2016.**

Next we'll install and run q2d3, a prototype that illustrates how to use the QIIME 2 SDK to build a web-based interface. This is based on the earlier [q2d2](https://github.com/gregcaporaso/q2d2) prototype. As this is a prototype, you shouldn't rely on any of the code in this package.

First, install the interface:

```bash
pip install https://github.com/qiime2/q2d3/archive/master.zip
```

You should then be able to launch the server, which will open a new web browser:

```bash
q2d3 serve
```

This will bring up a new web browser window that looks like the following:

[[images/q2d3-1.png]]

In the top pane, you'll see the installed plugins which each define their available workflows. Notice that these are the same plugins and workflows that are available through the command line interface above. In the bottom pane you'll see the artifacts that the system knows about. If you ran the full demo above, you should see four artifacts: the two that you downloaded, and the two that were created when you ran your command. (The artifact you downloaded above, ``feature-table-frequency.qza``, is referred to as ``table.qza`` in these illustrations.)

Choose the ``feature_table_to_pcoa`` workflow, which will open a new page that looks like the following:

[[images/q2d3-2.png]]

On this page, you'll select your inputs and name your outputs. The inputs corresponding to QIIME artifacts (``feature_table`` and ``phylogeny`` here) will be populated with the available artifacts that are of the correct type. Fill in the remaining values as illustrated in the above screenshot, and then click ``Go!``. This will open a Jupyter Notebook that will allow you to run your analysis:

[[images/q2d3-3.png]]

On this page, you can spend a minute reviewing the code that will be run and then selecting ``Cells > Run All``. This will execute all of the cells the the notebook, which in this case will compute a weighted UniFrac distance matrix, and then run principal coordinates analysis on that matrix.

After this completes, you can navigate back to the previous tab in your web browser. *After refreshing the page* you'll notice that you now have two new artifacts resulting from running that workflow:

[[images/q2d3-4.png]]

You should spend a few minutes experimenting with other workflows. When you're done, you can stop the server by returning to your command terminal and entering control-C.