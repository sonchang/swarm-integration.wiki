Originally, these were omitted since I didn't want to make it too swarm specific.

Introduce new dropdown field "schedulingAlgorithm" for picking scheduling algorithm:
- binpack
- random
- spread
- TODO: rancher
- none

Introduce new dropdown field "filterAlgorithm" for picking filtering algorithm:
- affinity
- constraint
- port
- health

Introduce new text field "overrideParams" to the cluster that can act as a passthrough to swarm server.  If provided, it will switch the values to the fields above to "none" and use this override string value instead.
