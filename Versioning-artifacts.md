This page describes, how to version artifacts, e.g. software tools, frameworks or documents

# Version numbering
Versions consist of three numbers, e.g. "1.3.1". All digits start with a "0" for the first release, so the first version is always "0.1.0". 
The digits of a version number have the following meaning:
major.minor.service.
An increased number in one of the digits marks the corresponding type of release of an artifact, e.g a version increased from "1.0.1" to "1.0.2" marks a service release, while a version increased from "1.0.1" to "1.1.1" marks a minor release.
The three types of releases have the following meaning:

* Service: Only contains fixes, does not add any new API (for software) or content (for documents).
* Minor: Adds new API (for software) or content (for documents), but remains compatible to the last minor release.
* Major: Changes existing API (for software) or content (for documents) and is not compatible with the previous major release

Only graduated projects are allowed to do releases starting with a "1" or higher.

# Process
Versions should only be increased once in preparation of a release according to the versioning scheme. As

# 
