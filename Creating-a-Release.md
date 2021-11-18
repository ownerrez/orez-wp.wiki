Releases are handled by Github actions.

To release a new version:

1. Update [readme.txt](https://github.com/ownerrez/orez-wp/blob/master/ownerrez/readme.txt):
   1. Set the `stable tag` to the new version number.
   1. Add a Changelog entry to match.
1. Update [ownerrez.php](https://github.com/ownerrez/orez-wp/blob/master/ownerrez/ownerrez.php):
   1. Set the global `OWNERREZ_VERSION` variable to the new version number.
   1. Set the comments (line 19) to the new version number.
1. Commit and push to Github.
1. Create a release in Github with a tag pointing to the last release named `v1.x.x` (e.g. [v1.0.0](https://github.com/ownerrez/orez-wp/releases/tag/v1.0.0)).