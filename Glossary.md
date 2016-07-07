This document is currently a placeholder for a QIIME 2 terminology glossary.

**``Action``**:

**``Artifact``**:

**``Method``**: an ``Action`` that takes some combination of ``Artifact``s and ``Parameter``s as input, and produces one or more ``Artifact``s as output. These output ``Artifact``s could subsequently be used as input to other QIIME 2 ``Method``s or ``Visualizer``s. ``Method``s can produce intermediate or terminal output in a QIIME analysis.

**``Parameter``**: a primitive (i.e., non-``Artifact``) input to a function.

**plugin**: a Python 3 (or Python 2/3) library that instantiates ``qiime.plugin.Plugin``, and registers ``Action``s, ``DataLayout``s, and/or ``SemanticType``s (TODO: *what else?*). QIIME 2 plugins provide all of the microbiome functionality that is accessible to users, and can be developed and distributed by anyone.

**``Plugin``**:

**``Pipeline``**: a combination of ``Actions``. This does not yet exist.

**QIIME 2**: Quantitative Insights Into Microbial Ecology 2, an awesome, extensible microbiome analysis pipeline.

**``Result``**:

**``Visualizer``**: an ``Action`` that takes some combination of ``Artifact``s and ``Parameter``s as input, and produces exactly one ``Visualization`` as output. Output ``Visualization``s, by definition, cannot be used as input to other QIIME 2 ``Method``s or ``Visualizer``s. ``Visualizer``s can only produce terminal output in a QIIME analysis.

**``Visualization``**:
