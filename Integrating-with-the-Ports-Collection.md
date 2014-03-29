## Introduction

Sometimes the state of the ports in the development overlay and the FreeBSD Ports Collection diverge:

  - Somebody commits a change to one or more ports in the (common) ports tree that has to be merged with
    the current state of the ports staged for development, optionally bumping the port revision for the
    affected ports.

  - An update from the overlay was made to the (common) ports tree, which usually comes with a lot of
    port revision bumps.

Both type of changes shall be migrated to the development overlay, otherwise `portshaker(8)` will not merge the ports in the overlay to the ports tree.  The script checks for the versions of the individual ports, that is how it can decide whether to merge ("overlap") the port in the overlay or not.  If the version of the overlaid port is lesser (including port revision), the merge will be aborted.

Hence an out-of-sync overlay is essentially useless, continuous integration is needed to keep it usable for the users.



