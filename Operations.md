#Operations

Operation is defined as some action that Apache Storm performs over ever coming data item (or batch of items) on one specific type of bolt. For example, it could be calculating the sum of coming values, count how many tuples are processed within the last minute, etc.

2 types

##SingleParticleOperation
operation on one Particle

##ParticleBatchOperation
operation on batch of Particles