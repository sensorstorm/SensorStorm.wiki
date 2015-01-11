The MetaParticles are always broadcasted to every bolt/instance of bolt within topology.

At this moment there are 2 types implemented: Timer MetaParticle and GracefulShutdown MetaParticle

###Timer MetaParticle
Sometimes there is a need in a specific timer for data processing instead of using the only available real-time  timer from Apache Storm. it could be needed for replaying the specific dataset processing, a special simulation, etc. 

Timer MetaParticle is the particle that sets the timer spread out through the whole SensorStorm topology.
It contains the timer which every bolt can use for every operation on data. For the details of implementation see Figure 1.

![Figure1. Timer MetaParticle](Timers.png)

Figure1. Timer MetaParticle

Timer MetaParticle contains the timer which the TimerMetaParticleHandler uses in executing of every operation on coming data. By using TimeControllerInterface handler first registers the needed type of operation to use this exact timer in its execution, and after that these operations use the timer in question.

###GracefulShutdown MetaParticle


At this moment is it in progress of implementation.