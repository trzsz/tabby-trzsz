# tabby-trzsz

[Tabby](https://tabby.sh/) plugin supports [trzsz](https://trzsz.github.io/) ( trz / tsz ), which similar to rz / sz, and compatible with tmux.

[![MIT License](https://img.shields.io/badge/license-MIT-green.svg?style=flat)](https://choosealicense.com/licenses/mit/)
[![npmjs tabby-trzsz](https://img.shields.io/npm/v/tabby-trzsz.svg?style=flat)](https://www.npmjs.com/package/tabby-trzsz)

## Installation

* Install [tabby](https://tabby.sh/) first, and then install the `trzsz` plugin.

![tabby-trzsz plugin](https://trzsz.github.io/images/tabby_trzsz.png)


* Install [trzsz](https://github.com/trzsz/trzsz) on the server.


## Configuration

* If the `Default upload path` is not empty, the path will be opened by default while choosing upload files.

* If the `Default download path` is not empty, downloading files will be saved to the path automatically instead of asking each time.

  > ⚠️ **Security Warning:** Avoid setting a default download path when connecting to untrusted servers. If a server is compromised, an attacker could initiate file transfers and have files saved directly to the configured directory without prompting you to choose a destination. Existing files could also be overwritten if the attacker knows their filenames. Downloaded files are not executed automatically, but they could pose a security risk if you accidentally open or run them later.
  >
  > Leaving the `Default download path` empty preserves the destination selection dialog for every incoming transfer. This gives you a chance to notice unexpected transfers and cancel them before any files are downloaded. Only configure a default download path for trusted servers.

* If you have `trz` on one of the `PATH` directory on the server, you can also enable drag files and directories to upload.

![tabby-trzsz config](https://trzsz.github.io/images/tabby_config.png)


## Screenshot

* Using trzsz in tabby

![tabby-trzsz screenshot](https://trzsz.github.io/images/tabby_trzsz.gif)


## Contact

* Feel free to email me <lonnywong@qq.com>.
