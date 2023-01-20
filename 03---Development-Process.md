# Development Process

The application is developed using a modified Feature model. Developers cannot commit to **main** branch.  All features are developed in feature branches. A feature can then be merged into development using Pull/merge request. The development branch is then merged into main once the feature is complete. 

All branches must be named using the following conventions :
 - `feature/issue-{issue number}` : use for application new features 
 - `bugfix/issue-{issue number}` : use for fixing application bugs / issues 

 examples :
 - feature/issue-15469
 - bugfix/issue-15469

 Developers should follow the following steps :
  - Updated the `master` : `git pull origin master`
  - create feature branch : `git checkout -b feature/issue-15469`
  - Develop the specified requirements
  - commit and Push the code
  - Raise a Pull request when the code meets **[Checklist]((#pr-checklist))**
  - Ask one of the peers for the review
  - Address the required review comments
  - Merge will then be approved by a team member

###  PR Checklist :
- [ ] I have executed `npm run lint` and resolved any outstanding errors. Most issues can be solved by executing `npm run format`
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] My changes generate no new warnings