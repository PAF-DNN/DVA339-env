# DVA339 Compilers: the course environment

A ready-made Linux machine in the browser with everything the labs need:
the .NET 8 SDK, clang and the LLVM tools (llvm-as, lli, opt), and Python 3.

## Start it

1. Click **Use this template → Create a new repository** (once).
2. In your new repository: **Code → Codespaces → Create codespace on main**.
3. Wait until the terminal appears (the first start takes a few minutes).
4. Check: `dotnet --version`, `clang --version` (18 or newer), `python3 --version`.

Upload your lab project into the codespace (drag it into the file explorer), then work as usual:

    dotnet build
    dotnet run -- -c < prog.jl > prog.ll
    clang prog.ll runtime.c -o prog && ./prog; echo $?
    python3 Lab2.4_Tests/run_tests.py . --all

## Hours

A verified student account (GitHub Education) has 180 core-hours a month, about 90 hours on the
standard 2-core machine; a free account has 120. A codespace stops by itself after 30 minutes
without activity. Stop it yourself when you are done: **Code → Codespaces → … → Stop codespace**.

## Working on your own computer instead

Lab 2.4 only needs clang 15 or newer: `brew install llvm` (macOS), `sudo apt install clang llvm`
(Linux and WSL on Windows).
