# Releasing

The version comes from the git tag. No files need a version bump.

1. Commit and push to `main`, and wait for the Tests workflow to pass.
2. Draft the bilingual release notes for review. Start from
   `git log --oneline <previous-tag>..HEAD` and keep only changes with real
   user impact. Keep them at the level of the commit subject: one line per change.
   Skip docs, CI, refactors, tests, and internal version bumps.
   Use this format:

   ```markdown
   ## English

   <summary>

   ## 中文

   <summary>

   **Full Changelog / 完整变更日志**: https://github.com/hhuangpanda/wechat-desktop-mcp/compare/<previous-tag>...<tag>
   ```
   Save the draft to `docs/tmp/release-notes.md`, replace existing file if it exists.

3. Tag and push the tag:

   ```bash
   git tag v1.0.0
   ```

   ```bash
   git push origin v1.0.0
   ```

4. In the repo's Actions tab, open the Release run, then **Review deployments** > **Approve and deploy**. This publishes to PyPI, then the MCP Registry and a GitHub Release follow on their own.

5. After the Release workflow creates the GitHub Release, replace the auto-generated body with the reviewed notes:

   ```bash
   gh release edit v1.0.0 --notes-file docs/tmp/release-notes.md
   ```

Use `vMAJOR.MINOR.PATCH`: patch for fixes, minor for new features, major for breaking changes.

## Mistakes

- A tag that isn't `vX.Y.Z` (such as `v1.0`) stops the workflow before building.
- To redo a tag before approving the PyPI job: `git tag -d v1.0.0`, then `git push origin :refs/tags/v1.0.0`, then tag again.
- A version already on PyPI can never be uploaded again, even after deleting it. Fix it with a new patch release.
