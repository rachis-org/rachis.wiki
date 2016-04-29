This document describes how to install the QIIME 2 framework, some QIIME 2 interfaces, and some QIIME 2 plugins. It then illustrates how to use the system to do a basic analysis on test data files using two different interfaces. To run this demo, you'll want to install [Miniconda](http://conda.pydata.org/miniconda.html) if you don't already have it installed (this isn't a hard requirement, but will simplify installing and using QIIME 2 if you're not an experienced Python developer). 

# Create a working directory and download example QIIME 2 artifact files

Start by creating a directory to work in and changing to that directory:

```bash
$ mkdir qiime2-test
$ cd qiime2-test
```

Then, download these demo ``.qtf`` (QIIME artifact) files to that directory: 
 * [`table.qtf`](https://github.com/qiime2/q2d3/raw/master/demo/analysis-dir/table.qtf)
 * [`phylogeny.qtf`](https://github.com/qiime2/q2d3/raw/master/demo/analysis-dir/phylogeny.qtf).

# Install QIIME 2 framework and command line interface

First we'll install ``qiime``, which is the QIIME 2 framework, and ``q2cli``, which is the QIIME 2 command line interface, in a new Python 3 conda environment. Since there are not official releases of these packages yet, you can install the development versions as follows. *(The `setuptools` specification seems to be required due to an issue described [here](https://github.com/pypa/setuptools/issues/523).)*

```bash
conda create -n q2test python=3.5 jupyter scikit-bio 'setuptools<20.5.0' -c biocore
source activate q2test
# install qiime and q2cli
pip install https://github.com/biocore/qiime2/archive/master.zip https://github.com/qiime2/q2cli/archive/master.zip
```

You can now run ``qiime --help`` to see the available commands. You can discover what plugins you currently have installed with ``qiime plugins``

```bash
qiime --help
qiime --plugins
qiime --version
```

There's not much to do without some plugins, so install the ``feature-table`` plugin and execute the ``qiime --plugins`` command again.

```bash
pip install https://github.com/qiime2/q2-feature-table/archive/master.zip
qiime --plugins
```

You should now see that you have one plugin installed.

If you call ``qiime --help`` again, you'll see that you now have a new command available, corresponding to that plugin. To see what subcommands that plugin defines, call it with ``-help``:

```bash
qiime feature-table --help
```

Install the ``diversity`` plugin as well. You'll then have two plugins installed, as well as a couple more workflows.

```bash
pip install https://github.com/qiime2/q2-diversity/archive/master.zip
qiime --plugins
qiime diversity --help
```

Next you should try to run a command that actually does some work. ``qiime diversity feature_table_to_pcoa`` is a good one to try. Here's the command I ran:

```bash
qiime diversity feature_table_to_pcoa --feature_table table.qtf --phylogeny phylogeny.qtf --metric unweighted_unifrac --depth 50 --distance_matrix uu-dm.qtf --pcoa_results uu-pc.qtf
```

# q2d3: a prototype web/Jupyter interface

Next we'll install and run q2d3, a prototype that illustrates how to use the QIIME 2 SDK to build a web-based interface. This is based on the earlier [q2d2](https://github.com/gregcaporaso/q2d2) prototype. As this is a prototype, you shouldn't rely on any of the code in this package.

First, install the interface:

```bash
pip install https://github.com/qiime2/q2d3/archive/master.zip
```

You should then be able to launch the server, which will open a new web browser:

```bash
q2d3 serve
```

When you're done, you can stop the server by entering control-C.
