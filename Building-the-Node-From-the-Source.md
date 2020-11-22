Git clone the source:

```bash
git clone --recursive --branch develop https://github.com/MeowCoinCore/meow-node.git
```

Change your directory to meow-node:

```bash
cd $(pwd)/meow-node
```

Configure boost or install precompiled binaries from repository:

```bash
sudo $(pwd)/util/build_prep/bootstrap_boost.sh -m
```

Make sure all submodules are loaded and up to date by forcing an update:

```bash
git submodule update --init --force --recursive
```

Generate the Makefiles with Cmake:

```bash
cmake -DBOOST_ROOT=/usr/local/boost/ -G "Unix Makefiles"
```

Finally compile the node:

```bash
make meow_node
```