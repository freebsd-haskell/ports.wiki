## Preparations

Remember to [integrate with the Ports Collection](Integrating-with-the-Ports-Collection) before attempting to do updates to the ports in the development repository.  The integration step should be done anyway, but it could be much more tedious to do after the ports have been updated.

Once it is done, have the "Haskell Porter" tool (see the [`hsporter` repository](https://github.com/freebsd-haskell/hsporter)) ready and working.  In order to do so, clone all the required repositories (note that the `ports` repository may be already present, everything is described from scratch here).

~~~~~~
$ git clone http://github.com/freebsd-haskell/hsporter
$ git clone http://github.com/freebsd-haskell/ports
~~~~~~

### The Tools

Despite its name, the `hsporter` repository accommodates two tools:

- `hsporter`, which is a standalone command-line tool for creating and adding new `hs-` ports.  See the [corresponding page](Adding-New-Ports) for more information on how to use it.

- `hsupdater`, which is to update the ports.  It can be run either as an non-interactive standalone tool from the command line or as an interactive tool from GHCi.  Running from GHCi is recommended and detailed below.

### Configuring `hsupdater`

Before launching `hsupdater` in GHCi, it has to be configured by creating a `hsupdater.conf` file.  The skeleton of this file should be already present as `hsporter/hsupdater.conf.sample`, so it could be just used as a template.

Most of the configurable settings (such as `dbdir` for the temporary package description database, `threads` for setting the number of concurrent download threads, or `updatesdir` for storing the updated version of the ports) are just fine.  That is, only `portsdir` should be modified.  So, replace `root_of_freebsd-haskell_tree` with the actual path of the `ports` clone.

~~~~~~
cd hsporter
cat hsupdater.conf.sample | sed 's|root_of_freebsd-haskell_tree|../ports|' > hsupdater.conf
~~~~~~

