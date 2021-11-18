Releases are handled by Github actions.

To release a new version:

1. Update [readme.txt](https://github.com/ownerrez/orez-wp/blob/master/ownerrez/readme.txt) with a new `stable tag` and Changelog entry to match.
1. Update [ownerrez.php](https://github.com/ownerrez/orez-wp/blob/master/ownerrez/ownerrez.php) with a matching version number in the global `OWNERREZ_VERSION` variable and in the comments (line 19).
1. Commit and push to Github.
1. Create a release in Github with a tag pointing to the last release named `v1.x.x` (e.g. [v1.0.0](https://github.com/ownerrez/orez-wp/releases/tag/v1.0.0)).