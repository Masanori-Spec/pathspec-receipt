# PathspecReceipt

[配布ZIPをダウンロード](./PathspecReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline Git tracked-path selection comparison and **exact old-ID replay** over supplied artificial index manifests. Understand how a change of pathspec, current directory, case, or path rename changes the tracked files that a read-only Git inventory would select. No live project repository is opened.

A familiar shell-looking pathspec can match a deeper directory by default. Explicit glob magic changes that behavior. Top magic changes the starting directory, icase changes matching, and exclude-only selection uses the implicit current-directory scope. A path with literal bracket/star characters can also collide with a wildcard match. A count alone does not explain which selected tracked items changed, nor whether the original set can be reproduced after a rename.

## Quick start

Python 3.10+ and an installed official Git (tested Linux Git 2.56.1 and 2.47.3). No other packages, network or paid service.

~~~sh
python pathspec_receipt.py examples/default-vs-glob/manifest.json > receipt.json
~~~

Optional exact replay to a **new** JSON file:

~~~sh
python pathspec_receipt.py examples/renamed-id/manifest.json \
  --replay-output replay.json > receipt.json
~~~

A manifest is version 1 plus before/after snapshots. Each snapshot supplies entries (id/path), cwd (root represented by empty string), and pathspecs (an array of individual Git pathspec arguments; no shell quoting or expansion).

~~~json
{
  "version": 1,
  "before": {
    "entries": [
      {"id":"a","path":"docs/a.txt"},
      {"id":"b","path":"docs/sub/b.txt"}
    ],
    "cwd":"",
    "pathspecs":["docs/*.txt"]
  },
  "after": {
    "entries": [
      {"id":"a","path":"docs/a.txt"},
      {"id":"b","path":"docs/sub/b.txt"}
    ],
    "cwd":"",
    "pathspecs":[":(glob)docs/*.txt"]
  }
}
~~~

The default pattern selects both tracked paths; explicit glob selects the first only. Supply stable IDs yourself; a renamed file keeps its ID. IDs are assertions, not inferred from contents, Git objects, names or similarity.

Exit codes: 0 no changes/findings and replay ready; 2 completed comparison with some findings or changed selection parameters (and possibly a ready replay); 3 replay was explicitly requested but withheld; 1 unsupported/invalid manifest or local Git error. An argument parser error can also return 2 without JSON. Input is unchanged; an existing replay-output path is refused. The optional --git argument selects an already installed Git executable; default resolves git on PATH.

## Evidence

Each snapshot records the implicit cwd scope (native query without pathspecs), every individual rule and its matched full paths, resulting selected paths/IDs and, per ID, positive candidate status, indexed include/exclude rule indices, implicit scope and final membership. For exclude rules, the tool removes only exclude magic to query the match set in the same synthetic cwd, then subtracts those from the union of positive matches (or the native empty-argument baseline if there are no positives). The actual native query of the entire supplied pathspec list is independently compared to this reconstruction; disagreement withholds the comparison rather than reporting an unsupported explanation.

The before/after receipt records:
- added/removed manifest ID and selected-new/removed-selected ID
- changed manifest path, retained selected ID renamed, selection lost/gained
- changed route evidence even if final membership did not change, and changed implicit cwd scope
- changed selection parameters even if selected paths are identical.

Route evidence uses actual matched raw pathspec strings, order and positive basis. It is a comparison of selection evidence, not an attribution of a specific Git's internal traversal order.

## Exact replay

For each originally selected ID still present after, emit one root-anchored literal pathspec in the candidate manifest, with that ID's candidate path. A selected path may have changed name while its ID remains fixed. The generated list is actually executed with the read-only native Git inventory command in the candidate's artificial index and must return exactly the old selection of stable IDs. If any old selected ID is missing, the whole replay is withheld and no replay JSON written. When the old selection was empty, the result is **not** an empty pathspec array (which would select the implicit cwd scope); one explicit top/glob/exclude-all pattern is tested instead.

The replay output records source manifest SHA-256, candidate cwd, pathspec argument array, checked IDs and paths. It is a preflight result only for the supplied finite tracked-file universe. Do not apply these arguments blindly to changing live repositories or different Git commands. In particular this does not approve or perform add, checkout, restore, rm, reset, publication, or file changes. It verifies ls-files only. No shell expansion or concatenated command execution; invocation is an argument vector with --.

## Bounded operation and limitations

App reads the supplied JSON only. Each snapshot becomes a disposable SHA-1 repo/index populated with normal mode 100644 constant synthetic blob entries, no actual file contents, no commits, remotes, user config, credentials, hooks or templates. It creates only scratch directories needed for the synthetic cwd. The installed Git commands are init, constant hash-object, update-index --index-info in this disposable repo, and ls-files --cached --full-name -z. The temporary repo is removed after each run. The subprocess environment has a fresh HOME/config path, suppresses system/global Git config and inherited GIT_* settings, controls case behavior, disables hooks by pointing to an empty scratch directory, and has no network operation. The input manifest is never used as a real repository location.

Only ordinary stage-0 tracked files (manifest names, not data); safe ASCII relative components, exact unique paths and unique stable IDs; no absolute, dot/dotdot, .git, backslash, control or non-ASCII paths, no file/directory collisions. Case-distinct names allowed (tested on case-sensitive Linux). Empty cwd or explicit synthetic directory, which may be empty but cannot collide with an indexed file. Manifest cap 1 MiB; up to 1,000 entries and 64 input pathspecs per snapshot; path length 240, bounded pattern length, stable ID up to 80 characters. Replay may contain up to 1,000 literal arguments.

Supported long magic: top, literal, glob, icase, exclude in nonduplicate combinations, with literal and glob mutually exclusive. Ordinary no-magic patterns supported. In wildcard mode * and ?, simple bracket sets/ranges with ! negation, explicit globstar as a complete ** path component. Trailing slash only on nonwildcard paths or literal magic. Literal magic may include wildcard-looking characters. Short magic, empty pattern or ordinary dot special pattern, attr, prefix, escaped patterns, complex brackets/POSIX classes, repeated stars outside explicit globstar, untracked/ignored files, filesystem path normalization, submodules, sparse index, symlinks, conflicts, alternate Git command scope and repository interactions are outside scope. Some valid Git syntax is intentionally rejected. A native Git warning/error or reconstructed/combined mismatch aborts the audit. No filesystem rename inference, content or revision equivalence, live environment/case-folding/platform parity or security assurance.

## Specific difference and primary references

Git's glossary documents default pathspec wildcards crossing directory separators, glob's slash boundary, top and icase, literal and exclusion semantics. Its implementation checks exact names and prefixes separately from wildcard matching, keeps the command's cwd prefix exact even when icase is used, and adds an implicit positive pathspec for an exclude-only list. git ls-files enumerates the index, not only the working tree. Git already performs selection; PathspecReceipt uses that native behavior rather than inventing a replacement and adds two finite snapshots, explicit identity across renames, per-rule match evidence, comparative consequence categories and verified exact old-ID replay. Other portfolio works IgnoreLatch analyzed ignore ancestor precedence, ArchiveBeacon Git archive exports, RefResolutionReceipt ref resolution and GitlinkQuay submodule links. This tool excludes those operations. Portfolio keyword search for pathspec found no exact repo; broader novelty and real-world demand have not been validated.

Primary sources:
- [gitglossary pathspec](https://git-scm.com/docs/gitglossary#def_pathspec)
- [git ls-files --cached, --full-name, -z](https://git-scm.com/docs/git-ls-files)
- [git update-index --index-info](https://git-scm.com/docs/git-update-index)
- [Git 2.56.1 pathspec.c](https://github.com/git/git/blob/v2.56.1/pathspec.c)
- [Git 2.56.1 dir.c, match_pathspec_item / match_pathspec_with_flags](https://github.com/git/git/blob/v2.56.1/dir.c)

## Examples and verification

Eleven common artificial CLI scenarios are included: default-vs-glob, cwd-shift, top-magic, literal-bracket, exclude-only, case-fold, renamed-id, removed-id, empty-selection, cross-scope, unchanged. Each includes the actual receipt and verified replay JSON when ready. The additional version-sensitive manifest has a separately recorded actual CLI outcome in verification/version-case*.json.

### Observed version difference

In the supplied src/sub cwd, the pathspec combination ["*.txt", ":(top,glob,exclude)*.csv"] selected the two synthetic note.txt paths in Git 2.56.1, consistent with the independent matcher and the isolated rule observations. Git 2.47.3 returned an empty list, even though the isolated positive and exclude queries implied the two paths. Seven combined-query discrepancies were observed in the 512 boundary combinations on 2.47.3; two were reproduced in a normally staged synthetic worktree as well as the artificial index. The app refuses every such inconsistent combined result, with counts and a bounded list of missing/unexpected paths, no replay output. Current 2.56.1 showed none in these suites. We do not infer that every build or repository is affected, nor assert an upstream bug cause or fix version outside these actual tested versions. Separate version-specific reports intentionally differ.

~~~sh
python -B tests/fixtures.py
python -B tests/oracle.py
python -B tests/boundaries.py
python -B tests/native_worktree.py
python -B tests/guards.py
~~~

Tests use a separate recursive character matcher, segment globstar matcher and union-minus-exclusions oracle over independent artificial path datasets; no Git-derived expected sets. Actual app and native isolated/combined queries, exact replays, membership and route evidence are checked. Boundary tests exercise every supplied rule against eight cwd contexts and multi-rule combinations. An additional real staged synthetic worktree is created normally using git add --all (only artificial files), and compared with the app's artificial index and independent oracle. Tests also challenge inherited Git config/index variables with fake sentinel files, and inspect actual CLI refusal/output. Set PS_GIT to a different already-installed Git path for each test. Reports in verification/ were generated under Python 3.12.16 / Git 2.56.1 and Python 3.13.5 / Git 2.47.3. Windows/macOS, real repos, untracked files, unsupported magic, downstream Git operations and commercial demand remain unverified.

MIT license.
