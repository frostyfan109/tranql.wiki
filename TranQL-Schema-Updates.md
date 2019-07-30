## Reasoners

#### We've added support for the following two reasoners:
1. The RTX Reasoner
2. The Indigo Reasoner

However, we have run into some issues with them.

#### RTX
The RTX reasoner seems to have some quirky behavior when handling curies.

For ChemBL curies, it only accepts the syntax "CHEMBL.COMPOUND:CHEMBL{}", rather than the traditional "CHEMBL:CHEMBL{}". This is simple enough to remedy in the backplane, but it raises concerns that there may be other curies that have similar syntaxes or quirks.

Also, RTX edges do not have weights.

#### Indigo
Currently, we cannot incorporate the Indigo reasoner into a query spanning multiple reasoners. This is because Indigo responses lack a knowledge map, which is required for multi-reasoner queries.

## Answer Merging and Equivalent Identifiers
#### Answer Merging
The answer merging (specifically in the `SelectStatement::execute_plan` method) in TranQL now accounts for multiple reasoners with identical transitions, which was previously neglected.

#### Equivalent Identifiers
The answer merging method in TranQL now pays attention to equivalent identifiers in order to better integrate results from multiple reasoners. It also has the capability to query the Bionames API, and soon the Robokop API, to resolve equivalent identifiers on nodes that lack them. The previous behavior of the answer merger resulted in equivalent nodes being represented as separate nodes in the graph. This meant that the links from the nodes would not be connected.