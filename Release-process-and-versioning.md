This wiki page is used by the current or future release manager to learn and know how to do a release. It is not of any interest to other developers or users.

# Versioning

We follow FlightGear's versioning scheme: development versions have a number that ends with "-git", for example, "2016.3-git", and actual releases get a number without it, for example, "2016.3". After having created a new release for 2016.3, the next development version becomes: "2016.4-git".

Note that development versions are temporary and are not released. Their sole purpose is to have a different version number from actual releases, so that the developers know which version they are dealing with (Git development or an actual released version) when receiving bug reports.

# Release process

The release process consists of a few steps:

1. Update `NEWS.md`

2. Update and commit the version number of the new release

3. Release a new version, which includes tagging the version commit and creating a branch based on the version commit (which should be in the `master` branch).

Creating the release must be done a couple of days before May 17th, August 17th, November 17th, or January 17th.

## GPG signing key (optional)

Git can sign commits and tags with a GPG key. If you have one (if you are unsure then you do NOT have one), use the following command to set your signing key:

```sh
git config --local user.signingkey AABBCCDD
```

Where `AABBCCDD` is the ID of your actual key.

Note that `git commit` uses `-S` (uppercase), while `git tag` uses `-s` (lowercase).

## Release a new version

We have to tag the latest commit in `master` and create a new branch. This new branch is used by the core developers of FlightGear and added to FGData. Any critical bug fixes for this release should be added to this new branch, as well as to master.

For the examples below, we assume that the current development version is "2016.3-git", the new released version is "2016.3", and the next development version is "2016.4-git".

This whole process must be done several days before the dates mentioned above. Around this day, the core developers of FlightGear will wake up and try to copy the new release branch to FGData. If you are too late, their behavior is undefined. It is very unlikely to get any notification from them.

1. Make sure your current branch is `master` and that `<aircraft-version>` in `c172p-set.xml` contains the version number of the current development version, for example: "2016.3-git".

2. Update `NEWS.md` and add a bullet list for the new version, 2016.3. Commit with commit message: "Update NEWS.md for 2016.3 release".

3. Update the version number in `c172p-set.xml` to the release version number: "2016.3". Commit the change and use the following commit message: "Version 2016.3".

4. Add a release tag to the last commit (which should be "Version 2016.3"). Add a tag with the version number of the new actual release. If current development version is 2016.3-git, then the release tag will be: `version/2016.3`.

   If you have a GPG key (if you are unsure, you do not have one), use the following command to create a GPG-signed tag:

   ```sh
   git tag -s version/2016.3
   git push --follow-tags
   ```

   You can verify the key with `git tag -v version/2016.3`.

   Otherwise (if you do NOT have a GPG key) use the following command:

   ```sh
   git tag -a version/2016.3
   git push --follow-tags
   ```

   You can add a message to the tag. Just use the tag itself, so write: "Version 2016.3".

5. Immediately after adding the release tag, create a branch for the new release. For example, if the release tag was `version/2016.3`, then use following command to create a new branch:

   ```sh
   git checkout -b release/2016.3
   git push -u origin release/2016.3
   git checkout master
   ```

6. Update the version number to the next development version, 2016.4-git. Make sure with `git branch` or `git status` that the current branch is `master`. Open `c172p-set.xml` and set `<aircraft-version>` to the new development version: "2016.4-git". Commit and push this change with the following commit message: "Version 2016.4-git" (Add `-S` to `git commit` to sign the commit with your GPG key if you have one).

7. Go to the [tags page on Github](https://github.com/Juanvvc/c172p-detailed/tags) and add release notes to tag `version/2016.3`.

8. Create a new issue called "Gather a list of features and bugs we fixed in 2016.4" with the following content:

   ```
   We should gather a list of all the new features, major changes, and bugs we fixed. Please create a list (use \* to create bullet points) here.
   
   * TODO
   
   Do not forget to update `NEWS.md` before creating the release. See https://github.com/c172p-team/c172p-detailed/wiki/Release-process-and-versioning
   ```
   
   Make sure to add a "help wanted" label.

9. Notify Stuart Buchanan ([**@stuartbuchanan**](https://github.com/stuartbuchanan)) on the mailing list that he can merge the new branch to FGDATA.