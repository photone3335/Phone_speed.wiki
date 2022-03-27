this file contains a lot of configs, but the main one to configure listed bellow.\
\
\
* frequency\
30 by default(if not specified)\
The frequency, in Hz, at which the filter will output a position estimate. It will then run continuously at the frequency specified here, regardless of whether it receives more measurements.\
\
\
* sensor_timeout\
1/frequency by default\
he period, in seconds, after which we consider a sensor to have timed out. In this event, node will predict cycle on the EKF without correcting it.

