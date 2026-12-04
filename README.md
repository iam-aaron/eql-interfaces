---
title: EverQuest Legends Custom UIs
description: Custom interface files for EverQuest Legends.
---

EverQuest Legends custom UI repository.

## Create a UI release

1. In GitHub Actions, select **Release UI** and choose **Run workflow**.
2. Select the branch, enter the top-level UI folder name, and choose a major,
   minor, or patch bump.
3. Run the workflow to create a release with the UI folder in a ZIP file.

A UI folder must contain `EQUI.xml` or an `EQUI_*.xml` file at its root. The
workflow uses the highest existing tag for that UI in the form
`<ui-name>-v<major>.<minor>.<patch>`. Tags with prerelease or build metadata
and invalid versions are ignored. A UI with no matching tags starts from
`0.0.0`, so its first patch, minor, or major release is `0.0.1`, `0.1.0`, or
`1.0.0`, respectively. The ZIP contains the folder's tracked files from the
selected branch.
