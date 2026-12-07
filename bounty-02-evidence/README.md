# S10 SDK RK3588 build evidence

PR: https://github.com/DeepRoboticsLab/sdk_deploy/pull/16

Official baseline: aebe93a7db39ecfec01af40ba269b8456b733d94  
Published source: 6906ecd31a063697d66fd0d61b2d9a8d89b537d3  
Published head: e1e482eb28d35c42f392968af08e21f47f8f636c  
Source tree: 46c8043108a9958437cc822e6462957eae10c52e  
Final tree including S10_BUILD.md: ced5855aa04e7a7f95870a4245aa59b869c199bd

This separate evidence branch does not add files to PR #16. The PR contains two commits and 71 changed files (+2563/-681).

Three paired rounds on the same native RK3588/LubanCat 4 host, using identical colcon command arguments, build environment, toolchain, 8 jobs, optimization levels, language standards and clean/cache protocol:
- Full median: official 94.525489 s, candidate 16.991232 s, 17.9753%.
- Gain-only incremental median: official 66.013616 s, candidate 1.994387 s, 3.0212%.
- Full paired percentages: 18.665179%, 17.634328%, 17.975292%.
- Incremental paired percentages: 3.066021%, 2.910027%, 3.044725%.

All paired samples meet the bounty's <=20% / <=10% performance thresholds. Not every full sample meets the separate, stricter 18% goal.

[S10-minimal-evidence.tar.gz](S10-minimal-evidence.tar.gz) contains raw formal logs, compilation databases, regeneration/install checks and reproduction scripts. SHA-256: 14c7f69d755fc37916b60dc4b886da6f16f8ccc8680086aeccb5173d2801c4ba.

[S10-minimal-results.json](S10-minimal-results.json) summarizes the tests.
[S10-publication-audit.json](S10-publication-audit.json) verifies paired command/environment equality and maps local/published commits. GitHub-created commits have different metadata and IDs; their trees are identical to the tested and locally packaged trees.

[S10-minimal-SHA256SUMS.json](S10-minimal-SHA256SUMS.json) is the original local-delivery manifest. It also lists historical/local artifacts that are not uploaded in this directory. The displayed JSON files are formatted for publication; use the original archive versions if checking their original delivery hashes. The archive is byte-for-byte unchanged.

The archive preserves prepublication reports, including the then-correct statement that the compact commits had not yet been pushed. Current publication status is shown above. The older public v6 is preserved at branch s10-build-optimization-v6-archive.

Nine offline functional checks plus build/install regression checks passed. This is native ARM build validation, not completed S10 robot acceptance. Final complete-SDK simulation, robot runtime checks and official acceptance remain outstanding.
