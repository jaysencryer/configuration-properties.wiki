These are useful git aliases I created for myself.

And here's the reminder of how to create one from the command line

`git config --global alias.<name> <command>`

```
[alias]
	co = checkout
	cob = checkout -b
	cmall = commit -am
	current = rev-parse --abbrev-ref HEAD 
	pup = !CURRENT=$(git current) && git push -u origin $CURRENT
        prumote = remote prune origin
```

* **co** - just a lazy checkout (clearly)
* **cob** - creates a new branch and checks it out
* **cmall** - commits all staged files with message you should provide
* **current** - gets the current branch name
* **pup** - pushes your current branch and creates an upstream one if it doesn't exist
* **prumote** - prunes local references of deleted remote branches 
