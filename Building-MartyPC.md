MartyPC can be built targeting Windows, Linux, MacOS and wasm*. 

It may be possible to build on other platforms, but I haven't tested. 

### All Targets

The first step to building MartyPC is installing Rust. Visit [the installation instructions at rust-lang.org](https://www.rust-lang.org/tools/install) and follow the instructions for installing Rust for your platform.

* Windows users will need to install the [MSVC build tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) when prompted.

Next, make sure you have git installed. You can use your system's package manager, or [install Git directly.](https://git-scm.com/downloads)

### Building for Windows

Building is fairly straightforward on Windows. 
* Open a command prompt
* `cd` to an appropriate directory
* clone the repository
  * `git clone https://github.com/dbalsom/martypc.git`
* `cd` into the /install directory in the newly cloned repository
* type `cargo run -r --features ega` (features may vary - see Cargo.toml for a list)

### Building for Linux

Building for Linux follows the same basic process, but you must have several development dependencies installed.
How you install them depends on your particular distribution.

### Building for MacOs
* Open a Terminal window
* `cd` to an appropriate directory
* clone the repository
  * `git clone https://github.com/dbalsom/martypc.git`
* `cd` into the /install directory in the newly cloned repository
* type `cargo run -r --features ega` (features may vary - see Cargo.toml for a list)

 