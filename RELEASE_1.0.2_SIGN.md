# Office tools 1.0.2 – ready, waiting for the owner's signature

This branch updates IPC to 2.0.2 (Excel import fix) and moves the 15 office tools (all passed the acceptance test) from "under development" into the live tools,
with their encrypted packages in `files/*_1.0.2.bin`. `catalog.json` changed, so `catalog.sig` is **not valid yet**:
do not merge this branch before re-signing, or every portal rejects the feed.

On the PC that holds `keys/private.key` (MY-TOOLS, `ai-tools-portal`):

```
git fetch origin && git checkout release/office-tools-1.0.2
dotnet <MY-TOOLS>/ai-tools-portal/build/tool/BuildTool.dll resign .  <MY-TOOLS>/ai-tools-portal/keys
dotnet <MY-TOOLS>/ai-tools-portal/build/tool/BuildTool.dll verifyfeed . <MY-TOOLS>/ai-tools-portal/keys   # must print: feed signature OK
git rm RELEASE_1.0.2_SIGN.md && git commit -am "Sign feed: office tools 1.0.2 released"
git checkout main && git merge --ff-only release/office-tools-1.0.2 && git push origin main
```
