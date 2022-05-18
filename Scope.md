# [Personas](https://github.com/mitchellciupak/nlog/issues/1)
* Self-Learner (self) - Someone who is learning many different tools and concepts, who is looking to organize the learning resources he/she uses to advance in a specific tool/software/language/etc. The Self-Learner is able to quickly identify resources that would be helpful to him/her, but does not have the time to organize them to be used later. Nor does the Self-Learner have the the time to prepare and organize their digital notebooks and note-taking software.
* Evaluator - Someone (can be the Self-Learner) who is looking to assess the time, effort, and value that the Self-Learner has put into learning categorially to assess the best path moving forward for the Self-Learner.

# [Use Cases](https://github.com/mitchellciupak/nlog/issues/2)
| Use Case No. | Persona | Scenario | Use Case |
|    :----:   |    :----:   |    :----    |    :----    |
| UC 1 | Self-Learner | The Self-Learner is organizing a new learning resource using nlog, the learning resources requires no annotation. | The user runs the import command (undecided via cli, browser extension, or web app) and sees after a short period of time for the new resource to appear in Notion (Media (including web clip) & Training Log). |
| UC 2 | Self-Learner | The Self-Learner is organizing a new learning resource using nlog, the learning resources will be annotated. | The user runs the import command (undecided via cli, browser extension, or web app) and sees after a short period of time for the new resource to appear in Notion (Media (including web clip) & Training Log). The user also sees after a short period of time for the new resource to be now populated in their OneNote, ready for annotation. |
| UC 3 | Self-Learner | The Self-Learner is starting to consume a new learning resource using nlog. | The user runs the start command (undecided via cli, browser extension, or web app) and sees after a short period of time for the time tracking for the learning resource in Notion Training Logs has started. |
| UC 4 | Self-Learner | The Self-Learner is organizing and starting to consume a new learning resource using nlog, the learning resources requires no annotation. | Use Case 1 + Use Case 3 |
| UC 5 | Self-Learner | The Self-Learner is organizing and starting to consume a new learning resource using nlog, the learning resources will be annotated. | Use Case 2 + Use Case 3 |
| UC 6 | Self-Learner | The Self-Learner is done consuming a new learning resource using nlog (undecided: may be automatically performed after a week of open training) | The user runs the stop command (undecided via cli, browser extension, or web app) and sees after a short period of time for the time tracking for the learning resource in Notion Training Logs has stopped. |
| UC 7 | Evaluator | The Evaluator is requesting a report between two time intervals. | The user runs the report command (undecided via cli, browser extension, or web app) and is given (undecided method (email, return, etc.) and format (pdf, html, md)) after a short period of time a report of time spent and resources used of all categories by category/alignment/path. |
| UC 8 | Evaluator | The Evaluator is requesting a report between two time intervals, filtered by the category/alignment/path. | The user runs the report command (undecided via cli, browser extension, or web app) and is given (undecided method (email, return, etc.) and format (pdf, html, md)) after a short period of time a report of time spent and resources used of the specific category/alignment/path filtered. |

# [Functional Requirements](https://github.com/mitchellciupak/nlog/issues/3)
| Functional Requirement No. | Function | Description |
|    :----:   |    :----:   |    :----    |
| FR 1  | nlog import [ url ] | Import and/or web clip content from URL into Notion Media Page and Notion Training Log Page, populating related metadata and organizing appropriate to convention |
| FR 2  | nlog import [ url ] --annotate | Import and/or web clip content from URL into Notion Media Page and Notion Training Log Page, populating related metadata and organizing appropriate to convention. Additionally, creating and importing the URL content into a OneNote page |
| FR 3  | nlog start [ id ] | Start the time tacking of a learning resource entry by id |
| FR 4  | nlog start [ url ] | Start the time tacking of a learning resource entry by URL |
| FR 5  | nlog stop [ id \ url ] | Stop the time tacking of a learning resource entry by id or URL |
| FR 6  | nlog report --start [time] --end [time] | Produce report based on time interval |
| FR 7  | nlog report --start [time] --end [time] --filter [ filter ] | Produce report based on time interval and filter |
| FR 8  | nlog list --filters | List all avail filters (user specific) |
| FR 9  | nlog list --ids | List all avail learning resource entries by id |
| FR 10 | nlog list --ids --filter [filter] | List all avail learning resource entries by id and filter |
| FR 11 | nlog auth login | Login via oauth to nlog |
| FR 12 | nlog auth connect --notion | Connect nlog to Notion account |
| FR 13 | nlog auth connect --onenote | Connect nlog to Microsoft Office Online account |
| FR 14 | nlog auth status | Produce status report based on connections to nlog, Notion, or MS Office Online |

# [Non-Functional Requirements](https://github.com/mitchellciupak/nlog/issues/4)
| Non-Functional Requirement No. | Category | Description |
|    :----:   |    :----:   |    :----    |
| NFR 1  | Security | The cli will authorize users using oauth and exchanged tokens |
| NFR 2  | Security | Information will be encrypted in transit using HTTPS |
| NFR 3  | Capacity | The application as a whole will be built to accommodate <10 users, per Issue #8 |
| NFR 4  | Compatibility | The cli will have very low system requirements, no strict requirements will be listed |
| NFR 5  | Compatibility | The cli will be primarily written for Linux based systems, but will be required to run on Windows Subsystem for Linux |
| NFR 6  | Availability | The backend will be running on Firebase Functions, so the application's availability will be dictated by Google's standards |
| NFR 6  | Scalability | The backend will be running on Firebase Functions, so the application's scalability will be dictated by Google's standards |
| NFR 7  | Disaster Recovery | There will be no DR plan for the backend, in the event of failure all data will be lost |

***

# Page Update Log
* 20220518 - Created, per [Sprint 0: Discovery ](https://github.com/mitchellciupak/nlog/projects/1)
* 20220518 - Added Personas, per [Issue #1: Define Personas](https://github.com/mitchellciupak/nlog/issues/1)
* 20220518 - Added Use Cases, per [Issue #2: Define Use Cases](https://github.com/mitchellciupak/nlog/issues/2)
* 20220518 - Added FRs, per [Issue #3: Define Functional Reqs](https://github.com/mitchellciupak/nlog/issues/3)
* 20220518 - Translating Use Cases to a Markdown Table for Readability
* 20220518 - Added NFRs, per [Issue #4: Define Non-Functional Reqs](https://github.com/mitchellciupak/nlog/issues/4)
* 20220518 - Updating all Markdown Tables to Left Align all Descriptions and examples of expected multi-line text