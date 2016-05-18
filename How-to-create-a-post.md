### 1. Navigate to the `_posts` directory.
![](http://tacoplanet.s3-us-west-2.amazonaws.com/Screen-Shot-2016-05-18-at-4.43.53-PM/Screen-Shot-2016-05-18-at-4.43.53-PM.png)

### 2. Create a new file for the post.
![](http://tacoplanet.s3-us-west-2.amazonaws.com/Screen-Shot-2016-05-18-at-4.50.58-PM.png)

### 3. Name the file.
It is important to use this format for naming the new post file...

```
YYYY-MM-DD-title-of-post.markdown
```

For example,
```
2016-05-18-public-safety-committee-consider-body-cam-policy-may-23.markdown
```

The title you give after the date will end up being in the permalink url. So it's best to keep it short and concise. For example, the post we are creating will live at: 

http://www.atxbodycam.com/posts/2016/05/18/public-safety-committee-consider-body-cam-policy-may-23

![](http://dsh.re/fcef5)

### 4. Fill in the body of the file.
- First, add metadata about the post at the top. This section is called Front Matter in the Jekyll world. It allows you to save variables or metadata about posts. For our purposes, we only need to tell Jekyll what layout are using, the title of the post, and a timestamp. Here is an example of a Front Matter section. You can use this as a template and copy paste it to the top of all new posts.

```
---
layout: post
title:  Austin Public Safety Committee to consider body cam policy Monday May 23 at 4pm
date:   2016-05-18 17:00:00
---
```

- Second, we can fill out the body of the post. It can include links and images and much more. The file is in `.markdown` format which means it has access to all the syntax tricks that Markdown provides. Here is a [link to some guides and examples Github provides about Markdown](https://guides.github.com/features/mastering-markdown/).
![](http://dsh.re/57f69)

### 5. Click on the green button to commit. You're done. Check the site to make sure the new page was published.