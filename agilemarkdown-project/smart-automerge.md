Title: smart-automerge  
Created: 2018-05-02 10:26 AM  
Modified: 2018-05-02 10:26 AM  
Author: mreider  
Status: hangar  
Assigned: falconandy
Estimate:

# Smart automerge

## Problem Statement

There are going to be conflicts when one person edits an overview file, and another person makes a change that directly conflicts with the first person's change. For instance, mreider could update a story to be flying, which would generate a new 0-overview page. Then falconandy could change that again. If falconandy sync before mreider does, mreider will have to figure out what to merge.

## Possible solution

Not sure what to do here. We could let the latest change win, perhaps, and override what someone else did, and then surface that error to the user? Let me know what you think.
