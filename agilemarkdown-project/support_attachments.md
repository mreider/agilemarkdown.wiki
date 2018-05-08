Title: support_attachments  
Created: 2018-05-02 02:01 PM  
Modified: 2018-05-02 02:01 PM  
Author: mreider  
Status: unplanned  
Assigned: falconandy  
Estimate:   

# Support support attachments

## Problem statement

There is no way to attach files to a story.

## Potential solution

First config with S3 secret and key with 'am attach config' this would ask for an s3 key / secret / bucket as follows:

```
am attach config
AWS_ACCESS_KEY_ID:
938fnb3ifb34yfb34
AWS_SECRET_ACCESS_KEY:
0-3kfhjw8wenwr9fsdnsef04
S3_BUCKET:
foo
```

This will save settings to ~/.am-config

Now I can run:

```
am attach -f 'filename-of-upload' -s 'filename-of-story'
Uploading filename-of-upload and attaching to filename-of-story
```

This will put the S3 URL at the bottom of the story:

```
[uploaded file name](link to s3)
```

If the attachment is a PNG, GIF, or JPG, the link will be an image in Markdown, rather than a link.


```
![uploaded image name](link to s3)
```
