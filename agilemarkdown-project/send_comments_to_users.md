Title: send comments to users  
Created: 2018-05-03 03:32 PM  
Modified: 2018-05-03 03:32 PM  
Author: mreider  
Status: hangar  
Assigned: falconandy
Estimate:   

# Send comments to users

## Problem statement

It would be awesome to comment on stories and notify the user that the comment was made.

## Possible solution

Comments could be made in the comments section of document as follows:

```
@username I think the problem here is that things are hard.
```

The next time a user does 'am sync' the CLI will look up the user's email in the user.yml file, and send the user a note as follows:

```
From: no-reply@domain.com
To: user@email.com
Subject: [Send comments to users] comment from @mreider
Body:

I think the problem here is that things are hard.
```

This requires a config setting in ~/.am-config

```
am config-comments
SMTP server:
smtp.example.com
PORT:
587
USER:
username-ggg
PASSWORD:
123456
```

When an email is sent using `am sync` the file should be updated as follows:

```
@username I think the problem here is that things are hard.
[SENT TIMESTAMP] # Note: don't remove timestamp or you'll get spammed
```

If there is a sent timestamp, the email will not be sent / resent.

## Comments

## Attachments
