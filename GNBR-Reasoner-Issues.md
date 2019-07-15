# GNBR Reasoner Issues
### Usage within TranQL
TranQL uses the GNBR Reasoner in order to annotate a Message object constructed from a TranQL query. Currently, there are several issues we face when trying to accomplish this.
### Issues:
* I'm not sure if the GNBR reasoner is supposed to do anything with the nodes, but it doesn't. It simply formats the nodes to be compliant with KGS 0.9.0.

* The response from the GNBR reasoner returns fewer edges than the request. The quantity of nodes remains the same.