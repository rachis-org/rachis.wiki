**Disclaimer:** *This wiki page is temporary documentation for QIIME 2 while we're in our pre-alpha-release development stage. These are primarily geared toward QIIME developers or users who are interested in experimenting with a pre-release version of QIIME 2. When we have our first official alpha release, these instructions will be available on the QIIME website, and will be much simpler. These instructions will currently will not work on Windows.*

This document describes how to install the QIIME 2 framework, some QIIME 2 interfaces, and some QIIME 2 plugins. It then illustrates how to use the system to do a basic analysis on test data files using two different interfaces. To run this demo, you'll need to install [Miniconda](http://conda.pydata.org/miniconda.html) if you don't already have it installed.

# Create a working directory and download example QIIME 2 artifact files

Start by creating a directory to work in and changing to that directory:

```bash
mkdir qiime2-test
cd qiime2-test
```

Next, download these demo ``.qza`` (QIIME zipped artifact) files to that directory:
 * [`feature-table-frequency.qza`](https://github.com/qiime2/q2-types/raw/master/q2_types/tests/data/feature-table-frequency.qza)
 * [`phylogeny.qza`](https://github.com/qiime2/q2-types/raw/master/q2_types/tests/data/phylogeny.qza)
 * [`q2-demo-sample-md.tsv`](https://dl.dropboxusercontent.com/u/2868868/q2-demo-sample-md.tsv)

(with `curl`):
 ```bash
curl -O https://raw.githubusercontent.com/qiime2/q2-types/raw/master/q2_types/tests/data/feature-table-frequency.qza
curl -O https://raw.githubusercontent.com/qiime2/q2-types/raw/master/q2_types/tests/data/phylogeny.qza
curl -O https://dl.dropboxusercontent.com/u/2868868/q2-demo-sample-md.tsv
 ```

# Install QIIME 2 framework and command line interface

First we'll install ``qiime``, which is the QIIME 2 framework, and ``q2cli``, which is the QIIME 2 command line interface, in a new Python 3 conda environment. Since there are not official releases of these packages yet, you can install the development versions as follows.

```bash
conda create -n q2test python=3.5 jupyter scikit-bio -c biocore
source activate q2test
# install qiime and q2cli
pip install https://github.com/qiime2/qiime2/archive/master.zip https://github.com/qiime2/q2cli/archive/master.zip
```

You can now run ``qiime --help`` to see the available commands. You can discover what plugins you currently have installed, as well as other information about qiime installation, by running ``qiime info``.

```bash
qiime --help
qiime info
```

There's not much to do without some plugins, so install the ``q2-types`` and ``q2-feature-table`` plugins and execute the ``qiime info`` command again.

```bash
pip install https://github.com/qiime2/q2-types/archive/master.zip https://github.com/qiime2/q2-feature-table/archive/master.zip
qiime info
```

All installed plugins will be listed here, so you should now see that you have two plugins installed.

If you call ``qiime --help`` again, you'll see that you now have two new commands available, corresponding to those plugins. To see what subcommands the ``q2-feature-table`` plugin defines, call it with ``--help``:

```bash
qiime feature-table --help
```

Install the ``q2-diversity`` plugin as well. You'll then have three plugins installed.

```bash
pip install https://github.com/qiime2/q2-diversity/archive/master.zip
qiime info
qiime diversity --help
```

Now you're ready to run a command that actually does some work. The ``qiime diversity core_metrics`` *Method* is a good one for this. This takes a feature table (a BIOM table, in QIIME 1 terminology), a phylogenetic tree, and a rarefaction depth as input. It will rarify the feature table to the requested rarefaction depth, then compute two alpha diversity metrics (Faith's PD and observed OTUs), four beta diversity metrics (Jaccard, Bray-Curtis, unweighted UniFrac, and weighted UniFrac), and then run principal coordinate analysis (PCoA) on resulting beta diversity distance metrics.

```bash
qiime diversity core_metrics --table feature-table-frequency.qza --phylogeny phylogeny.qza --counts-per-sample 100 --faith-pd-vector pd --observed-otus-vector obs-ots --unweighted-unifrac-distance-matrix uu-dm --weighted-unifrac-distance-matrix wu-dm --jaccard-distance-matrix j-dm --bray-curtis-distance-matrix bc-dm --unweighted-unifrac-pcoa-results uu-pc --weighted-unifrac-pcoa-results wu-pc --jaccard-pcoa-results j-pc --bray-curtis-pcoa-results bc-pc
```

At this stage you'll have generated data as QIIME Zipped Artifact (``.qza``) files.

QIIME plugins also provide *Visualizers* to help with interpretation of these data. We'll apply two visualizers here, and then learn how to interact with them directly. First, we'll install the [Emperor](http://biocore.github.io/emperor/) QIIME plugin:

```bash
pip install https://github.com/biocore/emperor/archive/new-api.zip
pip install https://github.com/qiime2/q2-emperor/archive/master.zip
```

We'll then generate one alpha diversity visualization, and one beta diversity ordination visualization:

```bash
qiime diversity alpha_compare --alpha-diversity pd.qza --metadata-file q2-demo-sample-md.tsv --metadata-category SampleType --visualization pd-compare
qiime emperor plot --pcoa uu-pc.qza --sample-metadata-file q2-demo-sample-md.tsv --visualization uu-emperor
```

Each of these will create a QIIME Zipped Visualization (``.qzv``) file. Different interfaces will provide support for interacting with these in their own ways, but on their own, these are simply zip files. They can be unzipped with graphical or command line zip tools (e.g., ``unzip``). You can view these using the command line interface as follows:

```bash
qiime tools view uu-emperor.qzv
qiime tools view pd-compare.qzv
```

# Working with other QIIME 2 interfaces

As a next step in exploring QIIME 2, you should work with other interfaces. In the same way that QIIME 2 plugins can be added or removed to change the functionality of QIIME, you can also change interfaces. In this tutorial we explored the command line interface, but unlike QIIME 1, the command line is only one possible interface for QIIME 2. You can next explore [[QIIME-Studio]], the first graphical user interface for QIIME 2, and the [[Artifact-API]], an *Application Programmer Interface* that is optimized for users working in [Jupyter Notebooks](http://jupyter.org).
