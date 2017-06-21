## Overview

The following document describes the scope of the testing for this module.   These are tests designed to be performed by users and do not reflect the automated code-based testing that has been developed for the module. 

Results from testing can be found in our [testing Github repository](https://github.com/digitalutsc/testing). A [spreadsheet](https://docs.google.com/spreadsheets/d/1ljg71DGi0cErYmHqOvwYZHGa8hMmZwQyLH0qHV43btQ/edit?usp=sharing) is available and open on Google Docs with the tests. 


## Scope

Tests are performed on the current and last released version of most supported software. The tests will be performed prior to a release. Testing is not completed for mobile browsers at this time. All tests are performed using [Islandora’s Release VMs.](http://islandora.ca/downloads) We test the installation, configuration, permissions and major features of the software using created users (not user1).

### Drupal Themes
* Bartik (versions)
* Bootstrap Business (versions)

### Browsers
* Firefox (versions)
* Chrome (versions)

### Islandora
* Drupal (versions)
* Fedora (versions)
* Islandora (versions)

## Testing Instructions

The following are roughly the steps and principles we follow to complete testing.

1. Download relevant VMs, modules, and browsers
2. Update the Wiki with the versions of Themes, Browsers, and Islandora you are testing
3. Copy the [testing spreadsheet](https://docs.google.com/spreadsheets/d/1ljg71DGi0cErYmHqOvwYZHGa8hMmZwQyLH0qHV43btQ/edit?usp=sharing) and duplicate sheets for different Islandora versions. 

6. Install the release to be tested and configure as per documentation. 
7. Ingest test material
8. Complete testing spreadsheet, reporting issues as they emerge. Note that a substantial reported issue should halt testing, and that testing should be restarted from the beginning after a fix has been submitted. Substantial issues will be as determined by consensus in the team. 


## Updating and Contributing to tests

If a new test is created, it should be added to the main testing spreadsheet so that it can be forked and used for new releases of the module.

## Help and Gotchas

For tests that require knowledge of an annotation PID or PID namespace, you will have to make a modification to the default solr block packaged with the module to show annotations and ensure that the block will show the PID for newly created annotations. Using this PID you can directly navigate to the standard Islandora view for the object. 
