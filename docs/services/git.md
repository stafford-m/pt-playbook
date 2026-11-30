# Git

## General Notes

git general

```bash
# Create a local copy of an exist repo
git clone

# Discards uncommitted local changes by restoring the specified file to its last staged or committed state
git checkout --.

# checks the integrity and connectivity of all objects
git fsck --full 

# command counts the number of unpacked object files.
git count-objects -v

# Lists both local and remote-tracking branches.
git branch -a

# list all git tags
git tag -l

# displays a single-line summary of every commit across all branches, tags, and references
git log --all --oneline

# scans for orphaned commits, files, and trees that are no longer referenced by any branch, tag, or history log
git fsck --unreachable --noreflogs

# scans for unreachable objects—such as deleted commits, dropped stashes, or staged files that were never committed—and extracts them into .git/lost-found/
git fsck --lost-found

# displays all currently saved stash entries
git stash list

# displays the reference log history for every reference in your local repository.
git reflog --all

# view detailed metadata and diffs about one or more Git objects, such as commits, tags, trees, or blobs
git show $object
```

# Credential Hunting

Use git-dumper to pull down the repo
```bash
git-dumper http://$ip/.git ./repo
```

Use trufflehog to search the repo for credentials
```bash
trufflehog git file://$(pwd)
```