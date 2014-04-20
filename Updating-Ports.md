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
