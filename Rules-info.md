| Rule name           | Description                                                                                                          | Type    |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---------|
| IssuesNeedLabel     | All issue must have at least one label                                                                            | Boolean |
| IssuesNeedAssignee  | All issue must have at least one assignee                                                                         | Boolean |
| IssueMinimalBody    |  All issue description must have at least the minimum number of characters defined. Set it to 0 to disable this rule  | Range   |
| PullNeedToFix       | All pull request must have to Fix/Close at least one issue                                                                | Boolean |
| PullNeedAssigneeWIP | All pull request who are at "WIP" state must have at least one assignee                                           | Boolean |
| AssignedIssueNeedMstone| All Assigned issue must have at least one Milestone                                          | Boolean |