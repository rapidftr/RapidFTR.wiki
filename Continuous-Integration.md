## Goals

* Run tests on pull requests, Merge pull requests only when build is already green
* Evergreen master (or at least > 99%)
* No overhead of a core team maintaining servers. The CI should *keep running*
* Less queuing

## Current CI Pipeline

* [Travis-CI](https://travis-ci.org/rapidftr/RapidFTR) runs on every pull request, and directly marks the pull request as red/green
* We merge only if the pull request is green
* [Jenkins](https://ci.rapidftr.com) runs after merging, and handles deployments tasks such as deploying to Dev/Test/UAT, uploading APKs, etc

One-time tasks such as generating an installer, etc **are not to be** delegated to the CI. Whenever a production release is made, generate the installer and upload it to the Releases folder, and be done with it.

## Deployment Process
