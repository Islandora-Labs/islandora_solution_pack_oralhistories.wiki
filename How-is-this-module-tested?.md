## Overview

The following document describes the scope of the testing for this module.  These are tests designed to be performed by users and do not reflect the automated code-based testing that has been developed for the module. 

Results from testing can be found in the tests folder in the repository. A template for testing is available in our [testing Github repository](https://github.com/digitalutsc/testing). A [google spreadsheet](https://docs.google.com/spreadsheets/d/1ljg71DGi0cErYmHqOvwYZHGa8hMmZwQyLH0qHV43btQ/edit?usp=sharing)is available and open on Google Docs with the tests. 


## Scope

Tests are performed on the current and last released version of most supported software. The tests will be performed prior to a release. Testing is not completed for mobile browsers at this time. All tests are performed using [Islandora’s Release VMs.](http://islandora.ca/downloads) We test the installation, configuration, permissions and major features of the software using created users (not user1).

### Drupal Themes
* Bartik 
* Bootstrap Business

### Browsers
* Firefox 
* Chrome 

### Islandora
* Drupal 
* Fedora 
* Solr
* Islandora 

## Testing Instructions

The following are roughly the steps and principles we follow to complete testing.

1.  After an official Islandora release is completed and the testing VM is provided, we modify our [testing spreadsheet](https://docs.google.com/spreadsheets/d/1QjUtGCo7VHdoiuPjXSpK-NV8iN0HweHk9k88eurS1Ow/edit?usp=sharing) to reflect code changes since the last release and ensure we have the correct versions of modules, themes, and browsers installed and configured as per the instructions. 
2. We then copy the [testing spreadsheet](https://docs.google.com/spreadsheets/d/1ljg71DGi0cErYmHqOvwYZHGa8hMmZwQyLH0qHV43btQ/edit?usp=sharing). This is the version we fill out during testing. Note: we use the Drupal [masquerade module](https://www.drupal.org/project/masquerade) to permit switches between test accounts.
3. We create relevant roles with appropriate permissions to use in our testing. 
4. We ingest test material from our [testing Github repository](https://github.com/digitalutsc/testing).
5. We complete testing spreadsheet, reporting issues as they emerge. If we encounter a substantial issue, testing is halted and restarted from the beginning after a fix has been submitted. 

## Updating and Contributing to tests

If a new test is created, it is reflected in the template in our testing repository (updated after release) and in the google testing document. 

