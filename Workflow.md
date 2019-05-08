### Start a new feature
**Note** this is a work in progress.

When you're assigned a story on the project board, before you start writing code you must create a feature branch for the feature you're about to implement.

```shell
$ cd /path/to/project
$ git checkout -b name-of-your-feature
```

Once you complete your story, commit your work and push your branch to your own fork of the repository on GitHub.


### Prepare and Submit a Pull Request (PR)

An overview of the development process is described below.  
TBD

##### 1. Preparation

Once you complete your task, make sure you have the latest changes from `upstream`. You should do the following from your feature branch.

```shell
$ git fetch upstream
$ git merge upstream/development
```

The above commands will merge the latest changes onto your feature branch.

Whenever you pull from upstream, verify that all tests pass :white_check_mark:. This precautionary measure ensures that any problems, caused by the merge, are identified and dealt with immediately.
 
```shell

```

If everything looks good, push to your repository on GitHub

```shell
$ git push origin 
```

##### 2. Submit a PR

Head over to your repository on GitHub and move to your feature branch. 
Your should see a green button `Compare & pull-request`. Click it then on the new page verify:
- The `base fork` should be `OpenPeerPowerAgileVentures/OPP_ui` 
- `base: develop`
- `head fork: <your-github-username>/OPP_ui`
- `compare: <your-feature-branch>`

Give your PR a title and add leave a comment explaining your changes. Members of the teams will then review your PR and merge it if there are no issues. In the event that you have to make some changes, commit them to your repository on the same branch. They will automatically be included in the current PR.

If you encounter any problems or are unsure of something, contact team members on the slack channel. 