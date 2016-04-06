# Advanced
## Where do the files go?
* `bin`:

  * The contents of `client` go into the `/bin` folder of the client zip
  * The contents of `server` go into the root directory of the server zip
* `config`
  * The contents of `common` go into the config directories of both zips
  * The contents of `server` and `client` go into their respective config directories.
    * Config for server only mods goes into `server` and config for client only mods goes into `client`
    * Common contains config for mods that are in *both* the server and the client
* `extra`
  * This folder is for anything that you want to put in the zip that does not fall into one of the other categories
  * Anything in the subfolders will be placed in the *root* of the "side's" zip
* `mods`
  * This folder is exactly like config, except these will be placed in the `mods` folder.
