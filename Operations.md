#Operations

Operation is defined as some action that Apache Storm performs over ever coming data item (or batch of items) on one specific type of bolt. For example, it could be calculating the sum of coming values, count how many tuples are processed within the last minute, etc.

Every Apache Storm tuple is converted into Particle which contains data value and also a timestamp. Therefore, all operations are performed on Particles.

There are 2 types of operations that are supported by the proposed library: SingleParticleOperation and ParticleBatchOperation.

##SingleParticleOperation
The 
operation on one Particle

##ParticleBatchOperation
operation on batch of Particles