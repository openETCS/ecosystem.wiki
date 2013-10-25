This guideline describes how to create new Feature Requests and Bug Reports for the openETCS Toolchain.
Feature Requests describe things, which are currently not implemented, Bug Report describe issues with existing features. Whenever it does not matter whether a Feature Request or a Bug Report is considered, this guideline will use the term Issue.

## The Feature Overview
The openETCS toolchain consist of several components, which are are provided by several projects. These projects might not even be part of openETCS. To find the right place to report an issue, the toolchain project provides a high-level [feature overview](https://github.com/openETCS/toolchain/wiki/Feature%20Overview). This list provides a mapping from user visible feature, e.g. SysML Editor to the project infrastructure, providing this feature.

## Reporting
The first step is to identify the right place to report an issue. This should be done by browsing the [feature overview](https://github.com/openETCS/toolchain/wiki/Feature%20Overview). In case the issue belongs to an existing feature, the issue should be created in the repository specified in the feature overview. This is also the case for enhancements of existing features. If it is unclear, where an issue should be reported, use the [toolchain issue tracker](https://github.com/openETCS/toolchain/issues). Please use the labels "Bug Report" or "Feature Request" in this case.

## Promoting your issue

## Writing good bug reports


## Moving issues
If issues have been created in the wrong repository or are re-assigned to a new project, the original issue should be referenced. A typical use case of this is when an issue has been created in the toolchain repository, but a sub-project is identified to actually solve the issue. As GitHub does not provide a simple way to move issues between repositories, a new issue should be created. As a first description, the original issue should be linked using this format:
openETCS/toolchain#1