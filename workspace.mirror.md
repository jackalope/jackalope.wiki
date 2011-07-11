# JCR feature request for workspace.mirror()

The purpose of this method is to be able to create "copies" of workspaces that do copy on write. Aka the creation of the copy is essentially "free", only when making changes to specific nodes will that and only that one node we stored in the "mirror". However the "mirrored" workspace should "shine through", aka the "mirror image" should have the exact state of the "mirrored" workspace even when changes are done to the "mirrored" workspace after the "mirror image" is created.

This would make it possible to work on changes to a "mirrored" workspace even on huge workspaces and more importantly without running into big merging issues and while maintaining the ability to preview the changes.
