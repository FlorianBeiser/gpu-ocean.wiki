This is the suggested work-flow, using private forks, short-lived branches, and pull requests.

## Setup: 
1. Start by forking the main repository to your own github user (button to the top right on github.com). This creates a copy of the whole repository, and will be your personal repository that you push to. Important: never push to the metno/gpu-ocean repository.

2. Clone your own repository to your computer using the following git command

    ```git clone git@github.com:<YOUR-GITHUB-USER>/gpu-ocean.git```

3. Add the upstream (READ ONLY!) to your remotes using

    ```
    git remote add upstream git@github.com:metno/gpu-ocean.git
    git remote set-url --push upstream no-pushing-allowed
    ```

## Workflow: 
1. Make sure you are on master

    ```git checkout master```

2. Make sure you are up-to-date with upstream/master

    ```git pull upstream master```

3. Create your new branch and check it out Try to only do one thing per branch (i.e., refactor, optimize, new development, etc. This should actually be per branch)

    ```git checkout -b <new_development_description>```

4. Do your changes. Commit often, and use descriptive commit messages. Try to only do one thing per commit (i.e., refactor, optimize, new development, etc. This should actually be per branch)

```
    git add ...
    git commit -m "Description here"
```

5. Push your branch with changes to your origin (NOT TO UPSTREAM!)

    ```git push origin <new_develpment_description>```

6. Create a pull request on Github.com with a descriptive message of what the pull request is for. Feel free to use phrases like ```@<username>: could you look at this?```, which for most people ends up with an email to their inbox.

7. Optional: To delete the feature/development-branch (AFTER PULL REQUEST HAS BEEN ACCEPTED!) use

    ```git push origin --delete <new_develpment_description>```

    To delete only the local branch use
    
    ```git branch -d <new_develpment_description>```

## On editing Pull Requests (from others)
https://help.github.com/articles/allowing-changes-to-a-pull-request-branch-created-from-a-fork/
https://coderwall.com/p/ffacww/editing-incoming-pull-requests

## How to avoid notebook output in git commits
Our notebooks are easily filled with large plots and animations of simulation results, and therefore become large. Additionally, it is hard (if not impossible) to investigate `git diff`, as the changed code is hidden among slightly changed figures and execution counters.

This guide explains how to configure git to ignore all notebook output and execution counters when working with git. The result is a filter and will only affect the version that is uploaded to github, and not your local version.

https://gist.github.com/pbugnion/ea2797393033b54674af

Alternatively, there is a script available in the repository which sets a filter such that animation outputs are removed from notebook when they get staged:
-   Run the python script `gitFilterIpynbAnimationsInstall.py` in the root folder of this repository

## Large Files:
See https://help.github.com/articles/installing-git-large-file-storage/


## Design Patterns

The following convention is applied

| Types        | Pattern          | 
| ------------ |:----------------:| 
| Class        | upper CamelCase  | 
| Functions    | lower camelCase  | 
| Variables    | snake_case       |  