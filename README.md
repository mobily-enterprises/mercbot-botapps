# Mercbot BotApps

Mercbot's ready-made BotApps, one JSON file each in `templates/`, in the shape a Mercbot app template has
(`packages/apps/templates/` in Mercbot, D-35, D-130, D-216).

A copy of Mercbot that names this repository in its configuration (`appsCatalogue: { repository }`) reads `main`'s
newest commit every 10 minutes. It checks every app as the apps that ship with Mercbot are checked: the app's save check
on its own tables, its upgrades, and each script's shape and its own tests. Only when every app passes does that exact
commit become the copy's ready-made apps, with no redeploy; a commit with a problem is refused, and the last good one
stays. Homes take an app's new version through Has updates.

To change an app, change its file here, keep its tests passing, and commit to `main`.
