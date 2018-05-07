Title: tag-stories  
Created: 2018-05-02 02:16 PM  
Modified: 2018-05-07 01:01 PM  
Author: mreider  
Status: hangar  
Assigned: falconandy  
Estimate:   

# Tag stories

## Problem statement

## Potential solution

Stories will have tag values like this:

Title: this thing is awesome
Created: 2018-04-30 02:08 PM
Modified: 2018-04-30 02:21 PM
tags: this that the_other_thing
Author: mreider
Status: flying
Assigned: jimmy
Estimate: 2

A user can show work with -t and a list of tags

```
am work -t this that the_other_thing
```

Please add tag list (and header) for 'am work' and 'am points' for example:

--------------------------------------
User | Title | Points | Tags
---------------------------------------

This will show a list of all tags:

```
am tags
```
