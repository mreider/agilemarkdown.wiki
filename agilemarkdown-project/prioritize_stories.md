Title: prioritize_stories  
Created: 2018-05-02 11:44 AM  
Modified: 2018-05-04 08:46 PM  
Author: mreider  
Status: flying  
Assigned: falconandy  
Estimate: 3  

# Prioritize stories  

## Problem statement

Stories at the gate, and in the hangar, should be stack ranked, so that the most important thing is at the top of the list. Without some kind of rank order, it won't be clear what is important and should be worked on next.

## Possible solution

A new command `am change-priority -s [status]`

This will show all of the stories that are in a certain status, very much the same as `am change-status`. Instead of changing the status, the user will change the priority liks this:

```
am change-priority
-------------------------------------------------------------
   # | User       | Title                            | Points
-------------------------------------------------------------
   1 | falconandy | overview page needs unique names |      1
   2 | falconandy | prioritize_stories               |
   3 | falconandy | smart-automerge                  |
-------------------------------------------------------------

Enter a sequence of numbers to reprioritize:
1 3 2
Reprioritized according to your sequence
```

This will require a new key / value pair in the metadata which will be "priority." That number can be any number, but stories are listed in order using that number in overview page, and in `am work` and any command for that matter (even the am change-* commands)

To calculate the number, divide the number of stories in the section, and multiply by ten so we can fit some stories in without having to run the command.

There should also be a way to shortcut the reprioritization, and re-number all the stories, by entering just two stories, rather than the whole sequence:

```
am change-priority
-------------------------------------------------------------
   # | User       | Title                            | Points
-------------------------------------------------------------
   1 | falconandy | overview page needs unique names |      1
   2 | falconandy | prioritize_stories               |
   3 | falconandy | smart-automerge                  |
-------------------------------------------------------------

Enter a sequence of numbers to reprioritize:
3, 1
Reprioritized according to your sequence
```

This will renumber all of the stories based on the "highest" number in the list. So since 1 was the highest, and now we want 3 to be above it, we would give story 3 a priority of 10, story 1 a priority of 20, and story 2 a priority of 30. If there were 6 stories, you could sequence up to 6:


```
am change-priority
-------------------------------------------------------------
   # | User       | Title                            | Points
-------------------------------------------------------------
   1 | falconandy | overview page needs unique names |      1
   2 | falconandy | prioritize_stories               |
   3 | falconandy | smart-automerge                  |
   4 | falconandy | overview page needs unique names |      1
   5 | falconandy | prioritize_stories               |
   6 | falconandy | smart-automerge                  |
-------------------------------------------------------------

Enter a sequence of numbers to reprioritize:
3, 5, 2, 1
Reprioritized according to your sequence
```

Hopefully this makes sense.
