## Map Loading
* `doLoadMap` will load a new map. It's a part of the `Game` interface, implemented by `GameImpl` in `Model/GameImpl.cpp`
* `doNewMap` and `doExportMap` are in that file too.
* `StandardMapParser` is able to load all of the map formats supported in TrenchBroom
* Methods in `StandardMapParser` are called from `MapReader`, which is actually used to load the map. The parser itself acts as a backend to the readers.