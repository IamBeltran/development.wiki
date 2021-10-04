# GIT ANNOTATIONS

[TOC]

## Articles

### Ignoring Files and Directories in Git (.gitignore)

Often, when working on a project that uses Git, you’ll want to exclude specific files or directories from being pushed to the remote repository. This is where `.gitignore` file comes in handy.

The `.gitignore` file specifies what untracked files Git should ignore.

#### What Files Should be Ignored?

Ignored files are usually platform-specific files or automatically created files from the build systems. Some common examples include:

- Runtime files such as log, lock, cache, or temporary files.
- Files with sensitive information, such as passwords or API keys.
- Compiled code, such as `.class` or `.o`.
- Dependency directories, such as `/vendor` or `/node_modules` .
- Build directories, such as `/public`, `/out`, or `/dist`.
- System files like `.DS_Store` or `Thumbs.db`
- IDE or text editor configuration files.

#### `.gitignore` Patterns

`.gitignore` is a plain text file in which each line contains a pattern for files or directories to ignore.

It uses globbing patterns to match filenames with wildcard characters. If you have files or directories containing a wildcard pattern, you can use a single backslash (`\`) to escape the character.

#### Comments

Lines starting with a hash mark (#) are comments and are ignored. Empty lines can be used to improve the readability of the file and to group related lines of patterns.

#### Slash

The slash symbol (`/`) represents a directory separator. The slash at the beginning of a pattern is relative to the directory where the `.gitignore` resides.

If the pattern starts with a slash, it matches files and directories only in the repository root.

If the pattern doesn’t start with a slash, it matches files and directories in any directory or subdirectory.

If the pattern ends with a slash, it matches only directories. When a  directory is ignored, all of its files and subdirectories are also  ignored.

#### Literal File Names

The most straightforward pattern is a literal file name without any special characters.

| Pattern       | Example matches                                      |
| ------------- | ---------------------------------------------------- |
| `/access.log` | `access.log`                                         |
| `access.log`  | `access.log` `logs/access.log` `var/logs/access.log` |
| `build/`      | `build`                                              |

#### Wildcard Symbols

**`\*`** - The asterisk symbol matches zero or more characters.

| Pattern | Example matches                                     |
| ------- | --------------------------------------------------- |
| `*.log` | `error.log` `logs/debug.log` `build/logs/error.log` |

**`\**`** - Two adjacent asterisk symbols match any file or zero or more directories. When followed by a slash (`/`), it matches only directories.

| Pattern      | Example matches                               |
| ------------ | --------------------------------------------- |
| `logs/**`    | Matches anything inside the `logs` directory. |
| `**/build`   | `var/build` `pub/build` `build`               |
| `foo/**/bar` | `foo/bar` `foo/a/bar` `foo/a/b/c/bar`         |

**`?`** - The question mark matches any single character.

| Pattern       | Example matches                           |
| ------------- | ----------------------------------------- |
| `access?.log` | `access0.log` `access1.log` `accessA.log` |
| `foo??`       | `fooab` `foo23` `foo0s`                   |

#### Square brackets

**`[...]`** - Matches any of the characters enclosed in the square brackets. When two characters are separated by a hyphen `-` it denotes a range of characters. The range includes all characters  that are between those two characters. The ranges can be alphabetic or  numeric.

If the first character following the `[` is an exclamation mark (`!`), then the pattern matches any character except those from the specified set.

### Working with git release branches

Release branches contain production ready new features and bug fixes that come from stable `develop` branch. In most cases, `master` branch is always behind `develop` branch because development goes on `develop` branch. After finishing release branches, they get merged back into `develop` and `master` branches so as a result both of these branches will match each other eventually. We will see that below.

- May branch off from `develop`.
- Must merge back into `develop` and `master`.
- Branch naming convention is `release/x-x-x`. The `x[major release]-x[release]-x[hot-fix]` signs represent the release tag. e.g. If the current tag in your  repository is "0.1.4" then your next tag will be "0.2.0" for release  branch. The one in the middle gets bumped up by "1" and the last one  gets reset to "0" so our new release branch name should be `release/0.2.0`. Next one will be `release/0.3.0`.

When working with release branches, you should open up a "pull  request" in GitHub so that your team members can see what you're  preparing to release. This is considered as the best practise!

#### Preparation

These steps are compulsory before start working on a new release branch because our local branch might be behind remote copy.

##### Step 1

Make sure we're on `develop` branch.

```bash
git branch* develop  master
```

##### Step 2

Fetch all remote updates.

```bash
git remote updateFetching origin
```

##### Step 3

Update local `develop` branch so it is up-to-date with remote copy.

```bash
git pull origin developFrom github.com:inanzzz/manual * branch            develop    -> FETCH_HEADAlready up-to-date.
```

##### Create release branch

#### Step 1

Check the current git status. As you can see below, `master` branch is behind `develop` branch at the moment.

```bash
git branch -avv* develop                            d99ca8a [origin/develop] Merge pull request #1 from inanzzz/feature/hello-world  master                             2f94f7d [origin/master] Very first commit  remotes/origin/develop             d99ca8a Merge pull request #1 from inanzzz/feature/hello-world  remotes/origin/feature/hello-world 5a93e5a Feature hello-world commit  remotes/origin/master              2f94f7d Very first commit
```

![img](http://www.inanzzz.com/asset//uploads/daee80967da1f013c9630c0a53c0447a854cc9fb.png)

#### Step 2

Create a release branch that branches off of local `develop` branch and tracks `origin/develop`.

```bash
git checkout -b release/0.1.0 origin/developBranch release/0.1.0 set up to track remote branch develop from origin.Switched to a new branch 'release/0.1.0'
```

```bash
git branch  develop  master* release/0.1.0
```

#### Step 3

Push release branch to remote repository.

```bash
git push origin release/0.1.0Total 0 (delta 0), reused 0 (delta 0)To git@github.com:inanzzz/manual.git * [new branch]      release/0.1.0 -> release/0.1.0
```

#### Step 4

If you go to GitHub, unlike feature branches, there won't be a  notification bar waiting for you to open a new "pull request" for the  release branch you've just pushed so you need to do it manually instead. To open a "pull request" for the release branch, hit "New pull request" button, compare `master` (base dropdown) branch to `release/0.1.0` (compare dropdown) branch, write a subject and a description for it.  This will open a "pull request" so that it can be reviewed by other team members. If what commits you're preparing to release are fine for the  rest of the team members then there is nothing to worry about. This  process just shows everyone what will be released. Do not use "Merge  pull request" button.

## References

- [Working with git release branches](http://www.inanzzz.com/index.php/post/cs32/working-with-git-release-branches)
