# GNBR Reasoner Issues
### Usage within TranQL
TranQL uses the GNBR Reasoner in order to annotate a Message object constructed from a TranQL query. Currently, there are several issues we face when trying to accomplish this.
### Issues:
* The TranQL client expects the message object to contain a knowledge graph compliant with the Translator Interchange standard version 0.1.0. (found at /tranql/backplane/translator_interchange.yaml). The GNBR Reasoner returns the knowledge graph in a version 0.9.0 KGS. However, this is an issue that should be dealt with on TranQL's end.
* I'm not sure if the GNBR reasoner is supposed to do anything with the nodes, but it doesn't.

* The response from the GNBR reasoner returns fewer edges than the request. The quantity of nodes remains the same.