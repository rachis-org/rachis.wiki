All QIIME 2 ``Artifacts`` have defined semantic types. This document is a placeholder for full documentation of how to use these types and how to define new semantic types in QIIME 2 plugins.

# Why define semantic types?

Defining semantic types allows us to ensure that the data that is passed to an ``Action`` is meaningful for the operation that will be performed. For example, a ``biom.Table`` object could contain presence/absence data (i.e., a ``1`` to indicate that an OTU was observed at least one time in a given sample, and a ``0`` to indicate than an ``OTU`` was not observed at least one time in a given sample). However, if that were provided to a function computing a quantitative diversity metric where OTU abundances are included in the calculation (e.g., weighted UniFrac), the function would complete successfully, but the result would not be meaningful.

QIIME 2 defines semantic types to help users avoid using functionality incorrectly, and to allow the system to reason about what ``Artifacts`` can be used with which ``Methods`` and ``Visualizers``.

# Known semantic types

The following semantic types are defined by, and importable from, the [`q2-types`](https://github.com/qiime2/q2-types) plugin. It is also possible to define semantic types in any plugin, so the available semantic types are not limited to those defined in `q2-types`. Instructions will be added soon for how to accomplish this.

``FeatureTable[Frequency]``: A feature table (e.g., samples by OTUs) where each value indicates the frequency of an OTU in the corresponding sample expressed as raw counts.

``FeatureTable[RelativeFrequency]``: A feature table (e.g., samples by OTUs) where each value indicates the relative abundance of an OTU in the corresponding sample such that the values for each sample will sum to 1.0.

``FeatureTable[PresenceAbsence]``: a feature table (e.g., samples by OTUs) where each value indicates whether an OTU is present or absent in the corresponding sample.

``Phylogeny``: A phylogenetic tree.

``DistanceMatrix``: A distance matrix.

``PCoAResults``: The results of running principal coordinate analysis.

``SampleData[AlphaDiversity]``: The results of computing an alpha diversity metric on one or more samples.
