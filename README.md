# DynamicStorage
Computational experiments on dynamic storage in urban drainage networks and on which pipes to equip with gates when the same layout must serve multiple storms.

This project quantifies how much stormwater an urban drainage network could temporarily retain in its existing pipes under a continuous-time transport model. It then asks a practical siting question: if only a limited number of pipes can be equipped with gates, which should be selected first, and how well does the same layout perform on storms not used to select it?

The experiments cover three drainage networks and 270 storm scenarios. A model-based placement method is compared with rankings based on SWMM outputs and upstream storage capacity, as well as randomly generated layouts. Each layout is evaluated using independently checkable lower and upper bounds on the reduction in unaccepted inflow, rather than a single estimate of the optimum. These bounds describe potential within the model; they do not predict real-time control performance or field benefits.
