The branching rules in the Mongoose project are simple:
![branching](http://i.piccy.info/i9/6700bf3f09868c317eddd903acbe59c5/1499776357/41859/732090/branching.png)
1. There's a separate "archive" branch for each release with name "release-vX.Y.Z" where "X.Y.Z" is a version number.
2. The integration branch is named "release-next" where "next" means the upcoming version placeholder.
3. The PR/merge to the master branch is performed when the release decision is made (all tests are ok, documentation is added, etc).
