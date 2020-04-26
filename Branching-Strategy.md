The master branch is considered to be pure. This means that whenever someone pulls the code down, master will build. Though, this does not guarantee that the build will always be usable. Releases will be marked using tags. Releases will be usable.

### Branching Strategy
* All code is directed to the master branch
* Any feature work is done on a separate feature branch
  * The feature branch naming convention is as follows: issuenumber_issuetitle (where issue_title is snake_case)
* When a feature is code-complete, a pull request will be submitted and reviewed
  * If accepted, the feature branch is merged into master and then the feature branch is deleted