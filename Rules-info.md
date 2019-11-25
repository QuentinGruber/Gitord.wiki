| Rule name           | Description                                                                                                          | Type    |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---------|
| IssuesNeedLabel     | All issue need to have at least one label                                                                            | Boolean |
| IssuesNeedAssignee  | All issue need to have at least one assignee                                                                         | Boolean |
| IssueMinimalBody    |  All issue need to have at least the set number of charactere in there description. Set it to 0 to disable this rule  | Range   |
| PullNeedToFix       | All pull request need to Fix/Close at least one issue                                                                | Boolean |
| PullNeedAssigneeWIP | All pull request who are at "WIP" state need to have at least one assignee                                           | Boolean |