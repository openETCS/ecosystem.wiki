This guideline describes how to create new Feature Requests and Bug Reports for the openETCS Toolchain.
Feature Requests describe things, which are currently not implemented, Bug Report describe issues with existing features. Whenever it does not matter whether a Feature Request or a Bug Report is considered, this guideline will use the term Issue.

## The Feature Overview
The openETCS toolchain consist of several components, which are are provided by several projects. These projects might not even be part of openETCS. To find the right place to report an issue, the toolchain project provides a high-level [feature overview](https://github.com/openETCS/toolchain/wiki/Feature%20Overview). This list provides a mapping from user visible feature, e.g. SysML Editor to the project infrastructure, providing this feature.

## Reporting
The first step is to identify the right place to report an issue. This should be done by browsing the [feature overview](https://github.com/openETCS/toolchain/wiki/Feature%20Overview). In case the issue belongs to an existing feature, the issue should be created in the repository specified in the feature overview. This is also the case for enhancements of existing features. If it is unclear, where an issue should be reported, use the [toolchain issue tracker](https://github.com/openETCS/toolchain/issues). Please use the labels "Bug Report" or "Feature Request" in this case.

## Promoting your issue
openETCS project is an open source project. Therefore, there is not a single vendor, which provides support or even an SLA. Therefore, issue reporters must be aware that there needs to be a motivation for tool developers to actually fix an issue. In any case, you should promote your issue:

* Submit your issue and wait whether somebody feels responsible
* Offer help to fix the issue
* If no one feels responsible, try to motivate somebody personally
* Get in contact with the project leader
* Consider to fix the issue yourself and file a contribution
* Be aware, that an issue might not be important to others

## Writing good bug reports
It is always anoying, when something goes wrong while using a tool. The moment when a tool crashes is usually the worst time to find the motivation to write a (good) bug report. However, only by reporting high-quality issues, software can be improved. Writing good bug reports significantly increases the chance to get a quick fix:

* Clear and concise: Provide a context for your issue, describe what you are doing as well as your set-up. Be aware that the developers have no idea, what you are currently doing. Add screenshots to make things even more clear. Provide the version of the tools you use, as well as the operating system.
* Steps to reproduce: The most important information to work on a bug are the steps to reproduce. If a developer cannot reproduce a problem, it is not possible to solve it. In turn, this is the biggest effort for you as a reporter. Try to repeat the latest steps, which led to the problem. Try to minize these steps, meaning try to isolate, which of your actions have actually caused the failure. Describe these steps in detail. Again, preparing steps to reproduce takes a lot of time, but creating them is the repsonsibility of the reporter. No one will ever fix a bug such as "Sometimes the tool crashes when working with it"
* Provide example data: If you can reproduce a bug with a certain data set, add this data to the bug report and mention it in the steps to reproduce.
* Provide test case: If you have the ability, write an automated test case triggering the problem
* Be nice: Reporting a bug often creates the feeling to point out a mistake, a developer has done. Be as nice as possible. State that you appreciate the work of the developer and be thankful for any help. Statements of frustration will decrease the chances to get help.


## Moving issues
If issues have been created in the wrong repository or are re-assigned to a new project, the original issue should be referenced. A typical use case of this is when an issue has been created in the toolchain repository, but a sub-project is identified to actually solve the issue. As GitHub does not provide a simple way to move issues between repositories, a new issue should be created. As a first description, the original issue should be linked using this format:
openETCS/toolchain#1
This will create a link enabling full traceability to the original issue.