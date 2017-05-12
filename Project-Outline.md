## Goals

The goals for this project are to develop a system for distributing perfSONAR that:

 * Does not depend entirely on a single development partner.
 * Is clear in its operation and easy to understand.
 * Can be easily reproduced and used by all of the partners.
 * Decouples development from production so compromise of the former doesn't lead to the same in the latter.


## Distribution Units (DUs)

The full repository (see [Directory Tree](Directory-Tree)) is divided up into _distribution units_, each of which represents the product of a single build process.  Initially, the DUs will be as follows:

 * `/repo/apt`
 * `/repo/yum`
 * `/production/debian`
 * `/production/el`
 * ~~`/staging/debian`~~  _Anotine indicates that this doesn't exist in a distributable form._
 * `/staging/el`
 * `/nightly/debian`
 * `/nightly/el`
 * `/vault`

Producing `/repo`, `/production`, `/staging` and `/nightly` as single DUs is something we should strive to do so they're always internally-consistent.

## Distribution Receiver

The [distribution receiver](https://github.com/perfsonar/distribution/blob/master/receiver) will be set up on each server (initially the `softwaredist` account on `download.perfsonar.net`) with separate storage areas for each of the DUs.  Each DU will have a unique SSH key pair, each authorized to use `rrsync` (restricted `rsync`) to populate only the area for that DU.

Whatever (or whoever) produces each DU will populate the storage area using `rsync` and the matching key.  Eventually, this process will fan out to all servers hosting the distribution.

## HTTP Server

An Apache virtual host configuration (to be built) which is easily customized for the local system will be available to the operator of the web server to be installed in its configuration.


