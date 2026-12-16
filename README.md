# Mounty release feed

Version tags only. The app reads this repo's releases to know when a newer Mounty exists, because GitHub hides a private repo's releases from anonymous requests. No source code and no installers live here.

## When a new version ships

1. Build the app and publish the release with its installers in the private repo.
2. Create a release here with the same tag and no assets.

gh release create vX.Y.Z --title "Mounty X.Y.Z" --notes "Version marker."

The app then compares its own version with the highest tag it sees here.