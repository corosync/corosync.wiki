There are quite some timeouts described in the corosync.conf man page what might be confusing. It's worth noting it's almost always bad idea to change any other than `token` and for larger clusters with good connectivity also `token_coefficient`. These two are used to calculate most of the other variables (it's possible to see real value in cmap as  `runtime.config.` prefix variables) and especially real used token timeout which is calculated as a `token + (number_of_nodes - 2) * token_coefficient` (used value is stored in runtime.config.totem.token cmap key). Token timeout defines how long corosync waits for a token until it marks it as lost.

It's worth noting there is no maximum time between node failure and creation of new membership. Nodes might join/fail/token can lost/... during various totemsrp algorithm stages.

But it's possible to definive minimal time between node failure and new attempt to create membership. It's `token timeout + consensus`. 

So for example cluster with 3 configured nodes will need 