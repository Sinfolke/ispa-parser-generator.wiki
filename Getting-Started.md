<html><head></head><body><h1>Getting Started</h1>
<p>Let's get ISPA built and running. The build is a little picky about toolchains, so we'll go slowly.</p>
<h2>What you need</h2>

  | Ubuntu | Windows
-- | -- | --
Compiler | Clang 20 with libc++ (latest Ubuntu) | MSVC (cl)
Build system | CMake, exactly version 4.3.2 | CMake, exactly version 4.3.2
Dependencies | vcpkg | vcpkg


<blockquote>
<p>⚠️ <strong>GCC can't build ISPA yet.</strong> Building with Clang on Windows hasn't been tested either. We know this is a limitation and we'd like to fix it.</p>
</blockquote>
<blockquote>
<p>⚠️ CMake has to be that exact version, so check <code>cmake --version</code> first if the configure step fails.</p>
</blockquote>
<h2>Build on Ubuntu</h2>
<p>First, tell the build where your copy of the repository lives and which compiler to use. <strong>Change <code>ISPA_SOURCE_DIR</code> to your own path.</strong></p>
<pre><code class="language-bash">export ISPA_SOURCE_DIR=/path/to/ispa-parser-generator
export CC=clang-20
export CXX=clang++-20
export CFLAGS="-stdlib=libc++"
export CXXFLAGS="-stdlib=libc++"
export LDFLAGS="-stdlib=libc++"
</code></pre>
<p>Then generate the build files:</p>
<pre><code class="language-bash">cmake -B cmake-build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_CHAINLOAD_TOOLCHAIN_FILE=$ISPA_SOURCE_DIR/cmake/toolchains/clang-libcpp.cmake \
  -DVCPKG_TARGET_TRIPLET=x64-linux-libcxx \
  -DVCPKG_OVERLAY_TRIPLETS=$ISPA_SOURCE_DIR/cmake/triplets
</code></pre>
<p>And build:</p>
<pre><code class="language-bash">cmake --build cmake-build-release
</code></pre>
<h2>Build on Windows</h2>
<pre><code class="language-bash">cmake -B cmake-build-release -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE="$VCPKG_INSTALLATION_ROOT/scripts/buildsystems/vcpkg.cmake"
</code></pre>
<p>A few things that commonly need adjusting:</p>
<ul>
<li>Point <code>CMAKE_TOOLCHAIN_FILE</code> at your own vcpkg installation if the path above doesn't work.</li>
<li>You might need to set <code>CMAKE_CXX_COMPILER</code> to the path of <code>cl.exe</code>.</li>
<li>MSVC may need other environment variables configured (using a <em>Developer Command Prompt</em> usually takes care of this).</li>
</ul>
<p>Then build with <code>cmake --build cmake-build-release</code>.</p>
<h2>Your first run</h2>
<p>Once you have the executable, generating a parser looks like this:</p>
<pre><code class="language-bash">&lt;ispa&gt; -d path/to/your/grammar/dir -l &lt;cpp&gt; -a LL -o generated/
</code></pre>
<ul>
<li><code>-d</code> points at the directory with your grammar files (it's scanned recursively)</li>
<li><code>-l</code> picks the output language (required)</li>
<li><code>-a</code> picks the parsing algorithm: <code>LL</code> gives you an LL(k) parser, and <code>LR(0)</code>, <code>LR(1)</code>, <code>LALR</code> and <code>LR(*)</code> give you the LR family. If you use Python pseudocode or fail blocks, <strong>start with <code>LL</code></strong>, since the LR family doesn't support them yet</li>
<li><code>-o</code> is where the generated files go</li>
</ul>
<p>Every option is covered in the [[Command Line Reference]]. When you're ready to write something, head to [[Your First Grammar]]. 🎉</p></body></html># Getting Started

Let's get ISPA built and running. The build is a little picky about toolchains, so we'll go slowly.

## What you need

| | Ubuntu | Windows |
|---|---|---|
| Compiler | **Clang 20** with **libc++** (latest Ubuntu) | **MSVC** (`cl`) |
| Build system | **CMake, exactly version 4.3.2** | **CMake, exactly version 4.3.2** |
| Dependencies | [[vcpkg](https://github.com/microsoft/vcpkg)](https://github.com/microsoft/vcpkg) | vcpkg |

> ⚠️ **GCC can't build ISPA yet.** Building with Clang on Windows hasn't been tested either. We know this is a limitation and we'd like to fix it.

> ⚠️ CMake has to be that exact version, so check `cmake --version` first if the configure step fails.

## Build on Ubuntu

First, tell the build where your copy of the repository lives and which compiler to use. **Change `ISPA_SOURCE_DIR` to your own path.**

```bash
export ISPA_SOURCE_DIR=/path/to/ispa-parser-generator
export CC=clang-20
export CXX=clang++-20
export CFLAGS="-stdlib=libc++"
export CXXFLAGS="-stdlib=libc++"
export LDFLAGS="-stdlib=libc++"
```

Then generate the build files:

```bash
cmake -B cmake-build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_CHAINLOAD_TOOLCHAIN_FILE=$ISPA_SOURCE_DIR/cmake/toolchains/clang-libcpp.cmake \
  -DVCPKG_TARGET_TRIPLET=x64-linux-libcxx \
  -DVCPKG_OVERLAY_TRIPLETS=$ISPA_SOURCE_DIR/cmake/triplets
```

And build:

```bash
cmake --build cmake-build-release
```

## Build on Windows

```bash
cmake -B cmake-build-release -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE="$VCPKG_INSTALLATION_ROOT/scripts/buildsystems/vcpkg.cmake"
```

A few things that commonly need adjusting:

- Point `CMAKE_TOOLCHAIN_FILE` at your own vcpkg installation if the path above doesn't work.
- You might need to set `CMAKE_CXX_COMPILER` to the path of `cl.exe`.
- MSVC may need other environment variables configured (using a *Developer Command Prompt* usually takes care of this).

Then build with `cmake --build cmake-build-release`.

## Your first run

Once you have the executable, generating a parser looks like this:

```bash
ispa -d path/to/your/grammar -l cpp -a LL -o generated/
```

- `-d` points at the directory with your grammar files (it's scanned recursively)
- `-l` picks the output language (required)
- `-a` picks the parsing algorithm: `LL` gives you an LL(k) parser, and `LR(0)`, `LR(1)`, `LALR` and `LR(*)` give you the LR family. If you use Python pseudocode or fail blocks, **start with `LL`**, since the LR family doesn't support them yet
- `-o` is where the generated files go

Every option is covered in the [[Command Line Reference]]. When you're ready to write something, head to [[Your First Grammar]]. 🎉