This wiki is currently acting as a scratchpad for Tacent installation instruction including environment setup, configuring with CMake, building and installing.

# Ubuntu

    sudo apt-get install clang
    sudo apt-get install ninja-build
    Got VS Code Insiders from snap store.
    update-alternatives --config c++     # Choose clang
    update-alternatives --config cc      # Choose clang

    # mkdir etc.
    cmake .. -GNinja
    cmake .. -GNinja -DCMAKE_BUILD_TYPE=Debug
    ninja install
    ninja -v install

    cmake .. -GNinja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=clang -DCMAKE_C_COMPILER=clang

