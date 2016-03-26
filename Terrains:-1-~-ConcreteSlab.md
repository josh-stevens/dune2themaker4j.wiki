# Concrete Slab
This guy doesn't do much. It implements ConstructionGround and Destructable. 

It's instantiated by the [DuneTerrainFactory.create()](https://github.com/josh-stevens/dune2themaker4j/wiki/Classes:-4-~-DuneTerrainFactory#create) method.

The ConstructionGround interface is just a marker interface to signal that this DuneTerrain can be built upon.

The Destructable interface requires the methods getHealth() and doDamage(). The health currently returns as 0 and doDamage does nothing.