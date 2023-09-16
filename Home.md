Welcome to the llvm_dbgmap wiki!

# Build
% git clone llvm_dbgmap @ llvm-project/llvm/lib/Transforms/

% build llvm


# Execution
% clang++ -emit-llvm -g -S input.cc

% ./bin/opt -load ./lib/libDbgmapPass.so --bugpoint-enable-legacy-pm --hello-world input.ll -S -o mod.ll

% ./bin/llc --relocation-model=pic -filetype=obj mod.ll

% clang++ mod.o -o my.exec

% dwarfdump -l my.exec

