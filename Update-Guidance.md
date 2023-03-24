To update simulations using the earlier implementations of AbcSmc to the current version, you'll roughly be performing the following steps:

 - get the `cmake` tool for your system
 - checkout the new version of AbcSmc repo
 - `git submodule update --init --recursive` (this fetches all the submodule dependencies)
 - at the root of AbcSmc:

```
make build
cd build
make abc
```

Then in your project, assuming you're using manually specified compile rules, you'll need to update paths to reach the headers for AbcSmc and the libraries produced during build. If your AbcSmc repository root directory is `$(ABC_DIR)`, then:

```
INCLUDES := -I$(ABCDIR)/include -I$(ABCDIR)/lib -I$(ABCDIR)/lib/sqdb/include -I$(ABCDIR)/lib/CCRC32/include -I$(ABCDIR)/lib/PLS/include -I$(ABCDIR)/lib/PLS/lib/eigen -I$(ABCDIR)/lib/jsoncpp/include
LIBS := -L$(ABCDIR)/build -L$(ABCDIR)/build/PLS -labc -lpls -ljsoncpp
```

Additionally, you'll need to update `#include "AbcSmc.h"` to `#include <AbcSmc/AbcSmc.h>`