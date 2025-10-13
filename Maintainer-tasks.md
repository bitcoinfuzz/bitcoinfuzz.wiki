**The goal is this page is track tasks related to the maintenance of this project.** 

## Recurring tasks

* Update modules every two weeks (started by 27th Oct) - @brunoerg on Bitcoin modules and @erickcestari on Lightning modules
* Update the modules/bugs wiki page every week (started by 27th Oct)

## General tasks

1. When someone opens a PR adding a new target, we should check:
   1. The target has been added to the **CI/CD workflow**.
   2. The target has been added to the **Docker**.
   3. We should run it for at least 1 hour to check any memory issue.

2. When a PR touches our CI, we should check:
   1. The change is also done on corpora's CI (if needed).
