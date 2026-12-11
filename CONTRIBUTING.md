# Contributing Guidelines

If you want to edit this website, you must be a member of the team (more on this [here](https://cu-esiil.github.io/AI-in-a-day_website/participate/)). Once you're a member of the team, follow this workflow to edit the website. **Post in our Slack channel if you have problems and others can help troubleshoot!**

## Required Software

- Git | [git-scm.com/install](https://git-scm.com/install/)
- Quarto | [quarto.org/docs/download](https://quarto.org/docs/download/)

## Editing the Website

To begin, clone the repository from GitHub if you have not already done so. After that, follow these instructions (all code should be run in the "Terminal" pane of RStudio/Positron/VS Code):

1. Make sure you are on the `develop` branch

```
git switch develop
```

2. Make sure your local version of `develop` is up-to-date

```
git pull
```

3. Create (and switch to) a new branch to do your work/

_Give your branch a short-but-concise name!_

```
git switch -c my-new-branch
git push -u origin my-new-branch
```

4. Start a live preview of the Quarto website

```
quarto preview
```

5. Edit the files you want to edit. Each time you save, your preview will update

6. Commit the files you edited _and_ **everything** that is changed and is in the "_freeze/" folder

7. Push to GitHub

```
git push
```

8. On [GitHub](https://github.com/CU-ESIIL/AI-in-a-day), click the large button labeled "Compare & pull request".

_You may need to refresh your GitHub page for it to appear_

9. In the resulting page, click "Create pull request"

10. Notify your sub-team leader to review your changes and give you feedback and/or merge the PR
