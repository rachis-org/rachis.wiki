The Artifact API is an application programmer interface for QIIME 2. This is useful for interactive use of QIIME 2, including in Jupyter Notebooks which is currently our primary target for use of this interface. This document will show you how use the Artifact API, and is intended to be run after you've run [[Installing-and-using-QIIME-2]]. The examples presented here assume that you already have QIIME and some plugins installed, and rely on the QIIME Artifacts you downloaded and generated in that tutorial.

The Artifact API is a part of the QIIME 2 framework, so does not need to be installed separately. This API is automatically generated, depending on which plugins are currently installed. To see this in action, begin by uninstalling the ``q2-feature-table`` plugin.

```bash
pip uninstall q2-feature-table
```

Then, open a Python interpreter such as IPython and enter the following command. You should get an error telling you that the plugin you're trying to access is not available. Leave the interpreter by typing ``exit``.

```python
>>> from qiime.plugin import feature_table
---------------------------------------------------------------------------
DistributionNotFound                      Traceback (most recent call last)
...
>>> exit
```

Then, reinstall the ``q2-feature-table`` plugin:

```bash
pip install https://github.com/qiime2/q2-feature-table/archive/master.zip
```

Open your interpreter, and you should now be able to import this plugin:

```python
>>> from qiime.plugin import feature_table
```

We'll now explore some of the same methods and visualizers, but this time in the interpreter. First, we'll load a QIIME 2 ``Artifact``, in this case a feature table. We'll then pass that to the ``q2-feature-table`` plugin's ``rarefy`` method, which will return a new Artifact.

```python
>>> from qiime.sdk import Artifact
>>> rarefied_table = feature_table.methods.rarefy(table=Artifact.load('feature-table-frequency.qza'), counts_per_sample=100)
```

While we recommend working with QIIME 2 ``Artifacts`` directly, it is possible to access the underlying data directly in a compatible *view* (or data structure). For example, you may want to access the rarefied feature table that was just created as a ``biom.Table`` object. You can do this as follows:

```python
>>> import biom
>>> biom_table = rarefied_table.view(biom.Table)
>>> print(biom_table.head())
# Constructed from biom file
#OTU ID	K3.H	K3.Z	M2.Middle.L	K3.A	K3.R
New.CleanUp.ReferenceOTU0	1.0	0.0	0.0	0.0	0.0
New.CleanUp.ReferenceOTU1	0.0	0.0	2.0	0.0	1.0
New.CleanUp.ReferenceOTU3	0.0	0.0	0.0	0.0	0.0
New.CleanUp.ReferenceOTU6	0.0	0.0	0.0	0.0	0.0
New.CleanUp.ReferenceOTU7	0.0	0.0	0.0	0.0	0.0
```

(We'll be adding support for viewing feature tables as ``pandas.DataFrame`` objects soon - you can track progress on this [here](https://github.com/qiime2/q2-types/issues/12).)

The ``rarefied_table`` artifact can be passed to methods of other QIIME 2 plugins. Here we'll compute the *Observed OTUs* metric using the ``q2-diversity`` plugin. The resulting ``Artifact`` will be of ``AlphaDiversity``, and we can access a ``pd.Series`` as a view of this ``Artifact``.

```python
>>> from qiime.plugin import diversity
>>> observed_otus = diversity.methods.alpha(table=rarefied_table, metric='observed_otus')
>>> import pandas as pd
>>> observed_otus.view(pd.Series)
K3.H           36
K3.Z           51
M2.Middle.L    28
K3.A           43
K3.R           48
K3.V           54
K3.K           31
K3.B           46
...
```

Finally, we can save our ``Artifact``s and exit the interpreter as follows:

```python
>>> rarefied_table.save('rare.qza')
>>> observed_otus.save('oo.qza')
>>> exit
```

One powerful feature of QIIME 2 is that you can combine interfaces. For example, you could develop a Python script that automatically processes files for you to generate result as we just did, and then perform analysis of those files using the command line interface or [[QIIME-Studio]]. For example, you could now continue your analysis and view some results on the command line as follows:

```bash
qiime diversity alpha_compare --alpha-diversity oo.qza --metadata-file q2-demo-sample-md.tsv --metadata-category Subject --visualization oo-compare
qiime tools view oo-compare.qzv
```
