Git clone the source:

`git clone --recursive --branch develop https://github.com/MeowCoinCore/meow-node.git`

Change your directory to meow-node:

`cd $(pwd)/meow-node`

Configure boost or install precompiled binaries from repository:

`sudo $(pwd)/util/build_prep/bootstrap_boost.sh -m`

Make sure all submodules are loaded and up to date by forcing an update:

`git submodule update --init --force --recursive`

Generate the Makefiles with Cmake:

cmake -DBOOST_ROOT=/usr/local/boost/ -G "Unix Makefiles"

Finally compile the node:

make meow_node