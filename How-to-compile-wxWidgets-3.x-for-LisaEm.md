This assumes the current 3.1.2 release, and that you're running on some Unixen like Linux; change the VER below to match whatever version you're using.
Download and extract that version in the current directory and run these commands.

```
export VER=3.1.2
export TYPE=gtk
cd wxWidgets-${VER}
mkdir build-${TYPE}
cd    build-${TYPE}
export CFLAGS="-fPIC" CXXFLAGS="-fPIC"
../configure --enable-unicode --disable-debug --disable-shared --without-expat  --disable-richtext --with-libxpm=builtin \
             --prefix=/usr/local/wx${VER}-${TYPE} && make && sudo make install
export PATH=/usr/local/wx${VER}-${TYPE}/bin/:$PATH
```

Be sure to re-run the `export PATH` command above when building LisaEm again if you're starting a new session.