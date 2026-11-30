# Red Hat bug/RFE workflow for partners

```mermaid
flowchart TD
    Start@{ shape: circle, label: "Start" } --> create-patch("Partner creates\nupstream patch")
    create-patch --> jira("Partner creates\nRed Hat Bug/RFE\nand adds link to upstream patch")
    jira --> |Urgent|case{"End customer creates\nRed Hat support case\n for bug/RFE"}
    case --> link{"Red Hat links\ncase to Bug/RFE for prioritization"}
    link --> downstream("Once merged upstream, \nRed Hat adds patch to Red Hat product")
    jira --> |Not Urgent|downstream
    downstream --> test("Red Hat may\nrequest partner\ntest/validate with RPM in Red Hat product")
    test -->|Pass|release("Red Hat releases\nin future release of Red Hat product")
    release -->Stop@{ shape: circle, label: "Stop" }
```
