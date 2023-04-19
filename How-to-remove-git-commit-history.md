# How to remove git commit history

* git checkout --orphan latest_branch
* git add -A
* git commit -am "Initial commit message" [#Committing](https://www.linkedin.com/feed/hashtag/committing) the changes
* git branch -D master [#Deleting](https://www.linkedin.com/feed/hashtag/deleting) master branch
* git branch -m master [#renaming](https://www.linkedin.com/feed/hashtag/renaming) branch as master
* git push -f origin master [#pushes](https://www.linkedin.com/feed/hashtag/pushes) to master branch
* git gc --aggressive --prune=all # remove the old files