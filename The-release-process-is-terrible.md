work in progress dot gif

### Glossary

__package__ _n._ the production of the `*.zip`, `*.tar.gz` and `*.tar.bz2` files by the `makepackages.sh` [script](/glfw/scripts) (created by `makerelease.sh`)

__build__ _n._ the compilation of the Windows binaries by the `build-*` [scripts](/glfw/scripts)

__release__ _n._ the documentation compilation and archive directory tree setup by the `makerelease.sh` [script](/glfw/scripts)

### An incomplete list of terrible 

- There is no automation of changelog extraction from `README.md`
- There is no automated testing of package output
- The scripts for release, build and package need improving
- The scripts should use cross-platform language where appropriate (CMake?)
- The build requires you to install 578 versions of VS and MinGW
- There is no automation of [website](/glfw/website) or [live](/glfw/glfw.github.io) updates
- The forum, RSS and GH announcement texts are barebones and dry
- There is no process for list of contributor credits for a release (including bug reporters)
