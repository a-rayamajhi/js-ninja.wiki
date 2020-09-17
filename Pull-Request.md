**Set Upstream**
```
git remote add upstream <repo url>
```


**Pull changes from upstream**

```
git pull upstream develop
```

**Branch off of `develop` branch. Suggested branch name username-<task #>**

> New Branch
```
git checkout -b arayamajhi-1
```
> Existing Branch
```
git checkout arayamajhi-1
```
> For Existing Branch, Merge changes to the working branch(arayamajhi-1)
```
git merge --no-ff develop
```

**Push changes to origin**
```
git add -A (add to stage)
git commit -m"<message> (Commit chang)
git push -uv origin <username>
```

**Make Pull request**

Go to gitHub Repo and make pull request to **upstream develop branch**

