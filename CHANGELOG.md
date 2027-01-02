# Changelog

## [v0.83.6](https://github.com/k1LoW/octocov/compare/v0.83.5...v0.83.6) - 2027-01-02

### Other Changes
- chore: bump go directive to 1.26.12 and x/net to v0.64.0 by @k1LoW in https://github.com/k1LoW/octocov/pull/840
- chore(deps): bump github.com/klauspost/compress from 1.19.2 to 1.20.2 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/839
- chore(deps): bump the dependencies group across 1 directory with 19 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/838
- chore: place Coverage constructor before its methods by @k1LoW in https://github.com/k1LoW/octocov/pull/845
- chore(deps): bump the dependencies group across 1 directory with 13 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/844
- chore(deps): bump the dependencies group across 1 directory with 4 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/837

## [v0.83.5](https://github.com/k1LoW/octocov/compare/v0.83.4...v0.83.5) - 2026-11-05

### Other Changes
- chore(deps): bump github.com/go-jose/go-jose/v4 from 4.1.4 to 4.1.6 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/829
- chore(deps): bump the dependencies group with 11 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/828
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/827

## [v0.83.4](https://github.com/k1LoW/octocov/compare/v0.83.3...v0.83.4) - 2026-10-27

### Fix bug 🐛
- fix: explain the measurements and fetches that a run skips by @k1LoW in https://github.com/k1LoW/octocov/pull/824
### Other Changes
- chore: bump go directive to 1.26.10 by @k1LoW in https://github.com/k1LoW/octocov/pull/825
- chore(deps): bump the dependencies group across 1 directory with 15 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/822
- chore(deps): bump the dependencies group across 1 directory with 6 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/820

## [v0.83.3](https://github.com/k1LoW/octocov/compare/v0.83.2...v0.83.3) - 2026-10-09

### Other Changes
- perf: build the variables of if conditions once per run by @wreulicke in https://github.com/k1LoW/octocov/pull/814
- chore: bump go directive to 1.26.9 and x/net to v0.60.0 by @k1LoW in https://github.com/k1LoW/octocov/pull/817
- perf: let viewer: custom reuse the variables of if conditions by @k1LoW in https://github.com/k1LoW/octocov/pull/816

## [v0.83.2](https://github.com/k1LoW/octocov/compare/v0.83.1...v0.83.2) - 2026-10-08

### New Features 🎉
- perf: walk the tree with filepath.WalkDir instead of filepath.Walk by @wreulicke in https://github.com/k1LoW/octocov/pull/812
### Other Changes
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/807
- chore(deps): bump the dependencies group with 8 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/808

## [v0.83.1](https://github.com/k1LoW/octocov/compare/v0.83.0...v0.83.1) - 2026-09-28

### Other Changes
- test: hold the changes page to loading nothing from outside itself by @k1LoW in https://github.com/k1LoW/octocov/pull/802
- perf: ask for the first runs of the branch fallback one by one by @k1LoW in https://github.com/k1LoW/octocov/pull/806
- chore(deps): bump Songmu/tagpr from 1.20.3 to 1.21.0 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/804
- chore(deps): bump the dependencies group with 9 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/803

## [v0.83.0](https://github.com/k1LoW/octocov/compare/v0.82.1...v0.83.0) - 2026-09-27

### Breaking Changes 🛠
- fix: bound the lookup of the previous report so storing the report keeps its time by @k1LoW in https://github.com/k1LoW/octocov/pull/799
### Other Changes
- ci: generate CREDITS with gocredits v1.0.0 from a make target by @k1LoW in https://github.com/k1LoW/octocov/pull/797
- perf: tell the pull request runs of a branch from its listing of runs by @k1LoW in https://github.com/k1LoW/octocov/pull/800
- perf: read the datastores of the central mode at once by @k1LoW in https://github.com/k1LoW/octocov/pull/801

## [v0.82.1](https://github.com/k1LoW/octocov/compare/v0.82.0...v0.82.1) - 2026-09-26

### Other Changes
- ci: install gocredits before tagpr prepares the release pull request by @k1LoW in https://github.com/k1LoW/octocov/pull/795

## [v0.82.0](https://github.com/k1LoW/octocov/compare/v0.81.0...v0.82.0) - 2026-09-25

### New Features 🎉
- feat: link to the page where octocov.dev has no report of the run to open by @k1LoW in https://github.com/k1LoW/octocov/pull/790
- feat: draw the changes page in the syntax colours octocov.dev draws by @k1LoW in https://github.com/k1LoW/octocov/pull/793
### Other Changes
- ci: render the page of viewer: artifact on octocov's own pull requests by @k1LoW in https://github.com/k1LoW/octocov/pull/792

## [v0.81.0](https://github.com/k1LoW/octocov/compare/v0.80.1...v0.81.0) - 2026-09-25

### Breaking Changes 🛠
- feat: choose where the values in the tables link to with viewer: by @k1LoW in https://github.com/k1LoW/octocov/pull/777
- feat: store artifact reports under the configured name and find each ref's by metadata by @k1LoW in https://github.com/k1LoW/octocov/pull/787
### Fix bug 🐛
- fix: number the changed lines of a pull request as the lines of the commit measured by @k1LoW in https://github.com/k1LoW/octocov/pull/779
- fix: compare a pull request against its base branch, then the default branch by @k1LoW in https://github.com/k1LoW/octocov/pull/788
### Other Changes
- ci: report the build size of octocov as a custom metric by @k1LoW in https://github.com/k1LoW/octocov/pull/771
- feat: delete the reports earlier runs of a pull request stored as artifacts by @k1LoW in https://github.com/k1LoW/octocov/pull/775
- chore: rebuild the page bundle in make build and check it in CI by @k1LoW in https://github.com/k1LoW/octocov/pull/780
- ci: rebuild the page bundle before goreleaser builds the release assets by @k1LoW in https://github.com/k1LoW/octocov/pull/781
- chore: build without cgo by @k1LoW in https://github.com/k1LoW/octocov/pull/782
- ci: build every release asset from one goreleaser config on one runner by @k1LoW in https://github.com/k1LoW/octocov/pull/784
- revert: stop deleting the reports earlier runs of a pull request stored as artifacts by @k1LoW in https://github.com/k1LoW/octocov/pull/786
- perf: point the metadata at the ID the upload answers with by @k1LoW in https://github.com/k1LoW/octocov/pull/789

## [v0.80.1](https://github.com/k1LoW/octocov/compare/v0.80.0...v0.80.1) - 2026-09-21

### Breaking Changes 🛠
- fix: settle on one orientation for the tables of a custom metric set by @k1LoW in https://github.com/k1LoW/octocov/pull/770
### Other Changes
- docs: refresh the README screenshots by @k1LoW in https://github.com/k1LoW/octocov/pull/768
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/767
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/766

## [v0.80.0](https://github.com/k1LoW/octocov/compare/v0.79.0...v0.80.0) - 2026-09-20

### New Features 🎉
- feat: let an output render the report's collapsible sections expanded by @k1LoW in https://github.com/k1LoW/octocov/pull/764
- feat: let each badge take its label, colors and icon from the config by @k1LoW in https://github.com/k1LoW/octocov/pull/765
### Fix bug 🐛
- fix: warn and carry on when a central datastore cannot be read by @k1LoW in https://github.com/k1LoW/octocov/pull/762

## [v0.79.0](https://github.com/k1LoW/octocov/compare/v0.78.0...v0.79.0) - 2026-09-19

### New Features 🎉
- feat: link the central index badges to octocov.dev by @k1LoW in https://github.com/k1LoW/octocov/pull/754
### Fix bug 🐛
- fix: place every file of a report by its own path in ls-files by @k1LoW in https://github.com/k1LoW/octocov/pull/760
### Other Changes
- chore(deps): bump go.opentelemetry.io/otel/sdk from 1.44.0 to 1.45.0 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/757
- chore(deps): bump the dependencies group across 1 directory with 10 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/758

## [v0.78.0](https://github.com/k1LoW/octocov/compare/v0.77.0...v0.78.0) - 2026-09-10

### New Features 🎉
- perf: re-sum a folded file in reCalc instead of folding it again by @k1LoW in https://github.com/k1LoW/octocov/pull/752
- feat: show the numbers behind each metric in the local table by @k1LoW in https://github.com/k1LoW/octocov/pull/753
### Fix bug 🐛
- fix: parse LCOV reports with repeated SF records, checksums, and colons in paths by @k1LoW in https://github.com/k1LoW/octocov/pull/725
- fix: give every map-keyed coverage parser a stable file order by @k1LoW in https://github.com/k1LoW/octocov/pull/730
- fix: count a line once when two Cobertura classes share a filename by @k1LoW in https://github.com/k1LoW/octocov/pull/731
- fix: count an LCOV line once when a record repeats a DA: line by @k1LoW in https://github.com/k1LoW/octocov/pull/735
- fix: stop the line and column walks at the top of their range by @k1LoW in https://github.com/k1LoW/octocov/pull/741
- fix: skip a block the line walks cannot dereference instead of panicking by @k1LoW in https://github.com/k1LoW/octocov/pull/746
- fix: anchor the fuzzy file match on a path segment and prefer the more specific candidate by @k1LoW in https://github.com/k1LoW/octocov/pull/748
- fix: count a Clover file from its lines and list it once by @k1LoW in https://github.com/k1LoW/octocov/pull/749
- fix: reject a block whose range no source file could have by @k1LoW in https://github.com/k1LoW/octocov/pull/747
- fix: skip a statement block whose count or statement number is omitted by @k1LoW in https://github.com/k1LoW/octocov/pull/751
### Other Changes
- feat: add the OGP image source by @k1LoW in https://github.com/k1LoW/octocov/pull/739

## [v0.77.0](https://github.com/k1LoW/octocov/compare/v0.76.0...v0.77.0) - 2026-09-08

### Breaking Changes 🛠
- feat: store the report of a ref under a key of its own by @k1LoW in https://github.com/k1LoW/octocov/pull/720
- fix: let the generated config report from every run by @k1LoW in https://github.com/k1LoW/octocov/pull/721
- feat: link the coverage values to octocov.dev by @k1LoW in https://github.com/k1LoW/octocov/pull/722
### Fix bug 🐛
- fix: link the compared coverage only when it came from an artifact by @k1LoW in https://github.com/k1LoW/octocov/pull/723
### Other Changes
- refactor: fix the lint failures that came with Go 1.26 by @k1LoW in https://github.com/k1LoW/octocov/pull/715
- chore(deps): bump the dependencies group with 7 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/718
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/717

## [v0.76.0](https://github.com/k1LoW/octocov/compare/v0.75.12...v0.76.0) - 2026-09-03

### Breaking Changes 🛠
- fix: prefix positive custom metric diffs with "+" by @a-vasyukov in https://github.com/k1LoW/octocov/pull/705
- patchThreshold and patchFailUnder for PR diff coverage threshold control by @Yasu-umi in https://github.com/k1LoW/octocov/pull/636
### Fix bug 🐛
- fix: paginate ListWorkflowJobs so testExecutionTime.steps covers every job by @k1LoW in https://github.com/k1LoW/octocov/pull/701
- fix: measure patch coverage before the report is shrunk by @k1LoW in https://github.com/k1LoW/octocov/pull/712
- fix: follow-ups to the patch coverage measurement by @k1LoW in https://github.com/k1LoW/octocov/pull/713
### Other Changes
- chore(deps): bump docker/login-action from 4.5.1 to 4.6.0 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/699
- chore(deps): bump the dependencies group with 6 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/700
- chore(deps): bump the dependencies group across 1 directory with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/709
- chore(deps): bump the dependencies group across 1 directory with 14 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/710
- chore: bump crypto to clear govulncheck, moving to Go 1.26 by @k1LoW in https://github.com/k1LoW/octocov/pull/714

## [v0.75.12](https://github.com/k1LoW/octocov/compare/v0.75.11...v0.75.12) - 2026-07-27

### Fix bug 🐛
- fix: insert a blank line before the octocov marker in PR body embed by @k1LoW in https://github.com/k1LoW/octocov/pull/696

## [v0.75.11](https://github.com/k1LoW/octocov/compare/v0.75.10...v0.75.11) - 2026-07-26

### Other Changes
- chore(deps): bump google.golang.org/grpc from 1.82.0 to 1.82.1 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/691
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/692
- chore(deps): bump the dependencies group with 8 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/694

## [v0.75.10](https://github.com/k1LoW/octocov/compare/v0.75.9...v0.75.10) - 2026-07-20

### Fix bug 🐛
- Handle execution counts as uint64 and tolerate u64-wrapped LCOV counts by @moznion in https://github.com/k1LoW/octocov/pull/688
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 11 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/690
- chore(deps): bump the dependencies group across 1 directory with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/689

## [v0.75.9](https://github.com/k1LoW/octocov/compare/v0.75.8...v0.75.9) - 2026-07-08

### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 7 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/678
- chore(deps): bump golang.org/x/image from 0.40.0 to 0.41.0 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/683
- chore(deps): bump the dependencies group across 1 directory with 6 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/682
- chore(deps): bump the dependencies group across 1 directory with 12 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/684

## [v0.75.8](https://github.com/k1LoW/octocov/compare/v0.75.7...v0.75.8) - 2026-05-20
### Other Changes
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/663
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/664
- chore(deps): bump github.com/go-git/go-git/v5 from 5.18.0 to 5.19.0 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/669
- chore(deps): bump the dependencies group across 1 directory with 10 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/670
- chore(deps): bump Songmu/tagpr from 1.18.3 to 1.19.0 in the dependencies group across 1 directory by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/667
- chore(deps): bump github.com/go-git/go-git/v5 from 5.19.0 to 5.19.1 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/672
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/671

## [v0.75.7](https://github.com/k1LoW/octocov/compare/v0.75.6...v0.75.7) - 2026-04-23
### Other Changes
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/654
- chore(deps): bump the dependencies group with 7 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/655
- chore(deps): bump go.opentelemetry.io/otel/sdk from 1.42.0 to 1.43.0 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/657
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/658
- chore(deps): bump the dependencies group with 10 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/659
- chore(deps): bump github.com/go-git/go-git/v5 from 5.17.2 to 5.18.0 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/660
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/661
- chore(deps): bump the dependencies group with 6 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/662

## [v0.75.6](https://github.com/k1LoW/octocov/compare/v0.75.5...v0.75.6) - 2026-04-03
### Other Changes
- chore(deps): bump the dependencies group with 4 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/649
- Document comment.updatePrevious by @kitsuyui in https://github.com/k1LoW/octocov/pull/651
- chore(deps): bump the dependencies group with 9 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/652
- chore(deps): bump github.com/go-jose/go-jose/v4 from 4.1.3 to 4.1.4 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/653

## [v0.75.5](https://github.com/k1LoW/octocov/compare/v0.75.4...v0.75.5) - 2026-03-19
### Other Changes
- refactor: fix modernize linter issues by @k1LoW in https://github.com/k1LoW/octocov/pull/645
- refactor: fix funcorder linter issues by reordering methods by @k1LoW in https://github.com/k1LoW/octocov/pull/647
- chore(deps): bump google.golang.org/grpc from 1.79.2 to 1.79.3 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/648

## [v0.75.4](https://github.com/k1LoW/octocov/compare/v0.75.3...v0.75.4) - 2026-03-17
### Fix bug 🐛
- fix: prefer path attribute over name in Clover XML parser by @k1LoW in https://github.com/k1LoW/octocov/pull/644
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 7 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/640
- chore(deps): bump the dependencies group across 1 directory with 13 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/641

## [v0.75.3](https://github.com/k1LoW/octocov/compare/v0.75.2...v0.75.3) - 2026-03-03
### New Features 🎉
- fix: support git worktree in GitRoot() and RootPath() by @k1LoW in https://github.com/k1LoW/octocov/pull/634

## [v0.75.2](https://github.com/k1LoW/octocov/compare/v0.75.1...v0.75.2) - 2026-03-02
### New Features 🎉
- fix: update Coverage.Format field when merging different coverage formats by @k1LoW in https://github.com/k1LoW/octocov/pull/632

## [v0.75.1](https://github.com/k1LoW/octocov/compare/v0.75.0...v0.75.1) - 2026-03-02
### Other Changes
- chore(deps): bump the dependencies group with 8 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/630
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/629

## [v0.75.0](https://github.com/k1LoW/octocov/compare/v0.74.6...v0.75.0) - 2026-03-01
### Breaking Changes 🛠
- feat: normalize coverage file paths when merging multiple formats by @k1LoW in https://github.com/k1LoW/octocov/pull/627

## [v0.74.6](https://github.com/k1LoW/octocov/compare/v0.74.5...v0.74.6) - 2026-02-26
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 9 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/623
- chore(deps): bump github.com/cloudflare/circl from 1.6.1 to 1.6.3 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/624
- chore(deps): bump the dependencies group across 1 directory with 4 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/622

## [v0.74.5](https://github.com/k1LoW/octocov/compare/v0.74.4...v0.74.5) - 2026-02-10
### Other Changes
- chore(deps): bump the dependencies group with 5 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/616
- chore(deps): bump github.com/go-git/go-git/v5 from 5.16.4 to 5.16.5 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/618

## [v0.74.4](https://github.com/k1LoW/octocov/compare/v0.74.3...v0.74.4) - 2026-02-06
### Fix bug 🐛
- fix: add required Scopes to credentials.DetectDefault for GCS and BigQuery by @k1LoW in https://github.com/k1LoW/octocov/pull/614

## [v0.74.3](https://github.com/k1LoW/octocov/compare/v0.74.2...v0.74.3) - 2026-02-02
### Other Changes
- chore(deps): bump the dependencies group with 4 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/607
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/606
- chore(deps): bump the dependencies group with 5 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/610
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/609
- fix: replace deprecated option.WithCredentialsJSON with credentials.DetectDefault by @k1LoW in https://github.com/k1LoW/octocov/pull/611
- docs: simplify coverage merging example using test sharding by @k1LoW in https://github.com/k1LoW/octocov/pull/612

## [v0.74.2](https://github.com/k1LoW/octocov/compare/v0.74.1...v0.74.2) - 2026-01-19
### Fix bug 🐛
- fix: prevent false detection of fork PRs in DetectCurrentPullRequestNumber by @k1LoW in https://github.com/k1LoW/octocov/pull/605
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 13 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/601
- chore(deps): bump the dependencies group across 1 directory with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/600
- chore(deps): bump the dependencies group with 5 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/603
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/604

## [v0.74.1](https://github.com/k1LoW/octocov/compare/v0.74.0...v0.74.1) - 2025-12-17
### Other Changes
- chore(deps): bump the dependencies group with 8 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/591
- chore(deps): bump the dependencies group with 8 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/595
- chore(deps): bump the dependencies group across 1 directory with 4 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/594
- chore(deps): bump github.com/expr-lang/expr from 1.17.6 to 1.17.7 by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/596

## [v0.74.0](https://github.com/k1LoW/octocov/compare/v0.73.1...v0.74.0) - 2025-12-05
### New Features 🎉
- Support full `.yaml` exntesions for configuration files by @raviqqe in https://github.com/k1LoW/octocov/pull/588
### Other Changes
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/585
- chore(deps): bump the dependencies group with 6 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/587

## [v0.73.1](https://github.com/k1LoW/octocov/compare/v0.73.0...v0.73.1) - 2025-11-21
### Other Changes
- chore(deps): bump docker/login-action from 3.5.0 to 3.6.0 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/569
- chore(deps): bump the dependencies group across 1 directory with 16 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/572
- chore(deps): bump the dependencies group with 5 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/574
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/575
- chore(deps): bump the dependencies group with 6 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/576
- chore(deps): bump the dependencies group across 1 directory with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/584
- chore(deps): bump the dependencies group across 1 directory with 13 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/583

## [v0.73.0](https://github.com/k1LoW/octocov/compare/v0.72.1...v0.73.0) - 2025-09-25
### Other Changes
- chore(deps): bump k1LoW/gostyle-action from 1.4.0 to 1.5.0 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/560
- chore(deps): bump the dependencies group with 9 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/561
- fix: support artifact re-upload by @k1LoW in https://github.com/k1LoW/octocov/pull/564
- chore(deps): bump cloud.google.com/go/storage from 1.56.1 to 1.56.2 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/563

## [v0.72.1](https://github.com/k1LoW/octocov/compare/v0.72.0...v0.72.1) - 2025-09-12
### Fix bug 🐛
- fix: handle nil or empty CustomMetrics in CustomMetricsAcceptable by @k1LoW in https://github.com/k1LoW/octocov/pull/557

## [v0.72.0](https://github.com/k1LoW/octocov/compare/v0.71.5...v0.72.0) - 2025-09-12
### New Features 🎉
- feat: suppport `acceptables` for custom metirics by @k1LoW in https://github.com/k1LoW/octocov/pull/553
### Other Changes
- chore(deps): bump Songmu/tagpr from 1.7.2 to 1.8.0 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/551
- chore: use k1LoW/errors instead by @k1LoW in https://github.com/k1LoW/octocov/pull/555
- chore(deps): bump golang.org/x/oauth2 from 0.30.0 to 0.31.0 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/550

## [v0.71.5](https://github.com/k1LoW/octocov/compare/v0.71.4...v0.71.5) - 2025-09-06

## [v0.71.4](https://github.com/k1LoW/octocov/compare/v0.71.3...v0.71.4) - 2025-09-05
### Other Changes
- chore(deps): bump the dependencies group with 2 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/548

## [v0.71.3](https://github.com/k1LoW/octocov/compare/v0.71.2...v0.71.3) - 2025-09-04
### Fix bug 🐛
- fix: fix GitRoot in config by @toiroakr in https://github.com/k1LoW/octocov/pull/545

## [v0.71.2](https://github.com/k1LoW/octocov/compare/v0.71.1...v0.71.2) - 2025-09-03
### Other Changes
- fix: update FileCoveragesTable to use relative working directory by @toiroakr in https://github.com/k1LoW/octocov/pull/543

## [v0.71.1](https://github.com/k1LoW/octocov/compare/v0.71.0...v0.71.1) - 2025-09-03
### Fix bug 🐛
- fix: DiffReport.FileCoveragesTable file name & path by @toiroakr in https://github.com/k1LoW/octocov/pull/542
### Other Changes
- doc: example of merging reports from multiple jobs by @exoego in https://github.com/k1LoW/octocov/pull/539

## [v0.71.0](https://github.com/k1LoW/octocov/compare/v0.70.0...v0.71.0) - 2025-09-01
### Breaking Changes 🛠
- Display not modified/but affected files  in file coverage by @toiroakr in https://github.com/k1LoW/octocov/pull/536
### Other Changes
- chore(deps): bump the dependencies group with 7 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/537

## [v0.70.0](https://github.com/k1LoW/octocov/compare/v0.69.0...v0.70.0) - 2025-08-29
### Breaking Changes 🛠
- fix: `ls-files` support monorepo directory structure by @k1LoW in https://github.com/k1LoW/octocov/pull/534
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 4 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/530
- chore(deps): bump the dependencies group across 1 directory with 10 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/532

## [v0.69.0](https://github.com/k1LoW/octocov/compare/v0.68.2...v0.69.0) - 2025-08-09
### New Features 🎉
- cmd: Refactor `badge` command into subcommands with shared flags by @umatare5 in https://github.com/k1LoW/octocov/pull/525
### Other Changes
- chore(deps): bump the dependencies group with 5 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/522

## [v0.68.2](https://github.com/k1LoW/octocov/compare/v0.68.1...v0.68.2) - 2025-08-03
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 9 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/517
- chore(deps): bump docker/setup-buildx-action from 3.10.0 to 3.11.1 in the dependencies group by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/516
- chore(deps): bump the dependencies group with 7 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/519
- chore(deps): bump the dependencies group with 3 updates by @dependabot[bot] in https://github.com/k1LoW/octocov/pull/521

## [v0.68.1](https://github.com/k1LoW/octocov/compare/v0.68.0...v0.68.1) - 2025-06-16
### Other Changes
- chore(deps): bump github.com/cli/go-gh/v2 from 2.12.0 to 2.12.1 by @dependabot in https://github.com/k1LoW/octocov/pull/507
- chore(deps): bump the dependencies group with 4 updates by @dependabot in https://github.com/k1LoW/octocov/pull/506
- chore: update go directive version by @k1LoW in https://github.com/k1LoW/octocov/pull/514
- chore(deps): bump the dependencies group across 1 directory with 2 updates by @dependabot in https://github.com/k1LoW/octocov/pull/513
- chore(deps): bump the dependencies group across 1 directory with 17 updates by @dependabot in https://github.com/k1LoW/octocov/pull/512

## [v0.68.0](https://github.com/k1LoW/octocov/compare/v0.67.2...v0.68.0) - 2025-05-23
### Breaking Changes 🛠
- fix: use big.Rat for precise calculation by @k1LoW in https://github.com/k1LoW/octocov/pull/504

## [v0.67.2](https://github.com/k1LoW/octocov/compare/v0.67.1...v0.67.2) - 2025-05-19
### Other Changes
- chore(deps): bump the dependencies group with 2 updates by @dependabot in https://github.com/k1LoW/octocov/pull/501

## [v0.67.1](https://github.com/k1LoW/octocov/compare/v0.67.0...v0.67.1) - 2025-05-15
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 4 updates by @dependabot in https://github.com/k1LoW/octocov/pull/499
- chore(deps): bump the dependencies group with 13 updates by @dependabot in https://github.com/k1LoW/octocov/pull/500

## [v0.67.0](https://github.com/k1LoW/octocov/compare/v0.66.0...v0.67.0) - 2025-04-21
### New Features 🎉
- Add comment.updatePrevious flag by @Paxa in https://github.com/k1LoW/octocov/pull/484
### Other Changes
- chore(deps): bump Songmu/tagpr from 1.5.1 to 1.5.2 in the dependencies group by @dependabot in https://github.com/k1LoW/octocov/pull/490
- chore(deps): bump the dependencies group with 4 updates by @dependabot in https://github.com/k1LoW/octocov/pull/491

## [v0.66.0](https://github.com/k1LoW/octocov/compare/v0.65.2...v0.66.0) - 2025-04-15
### New Features 🎉
- Add status of diff files on PR report by @TP-113 in https://github.com/k1LoW/octocov/pull/486
### Other Changes
- chore(deps): bump the dependencies group with 6 updates by @dependabot in https://github.com/k1LoW/octocov/pull/489

## [v0.65.2](https://github.com/k1LoW/octocov/compare/v0.65.1...v0.65.2) - 2025-04-08
### Other Changes
- chore(deps): bump the dependencies group with 6 updates by @dependabot in https://github.com/k1LoW/octocov/pull/479
- migrate .golangci.yml by @TP-113 in https://github.com/k1LoW/octocov/pull/481
- chore(deps): bump the dependencies group with 3 updates by @dependabot in https://github.com/k1LoW/octocov/pull/478
- chore(deps): bump goreleaser/goreleaser-action from 6.2.1 to 6.3.0 in the dependencies group by @dependabot in https://github.com/k1LoW/octocov/pull/482
- chore(deps): bump the dependencies group across 1 directory with 10 updates by @dependabot in https://github.com/k1LoW/octocov/pull/485
- chore: fix lint warn by @k1LoW in https://github.com/k1LoW/octocov/pull/487

## [v0.65.1](https://github.com/k1LoW/octocov/compare/v0.65.0...v0.65.1) - 2025-03-22
### Other Changes
- ci: pin dependencies using pinact by @k1LoW in https://github.com/k1LoW/octocov/pull/474
- chore(deps): bump github.com/golang-jwt/jwt/v4 from 4.5.1 to 4.5.2 by @dependabot in https://github.com/k1LoW/octocov/pull/477

## [v0.65.0](https://github.com/k1LoW/octocov/compare/v0.64.0...v0.65.0) - 2025-03-17
### New Features 🎉
- [Feature Reqeust] Add message to code metrics report by @terut in https://github.com/k1LoW/octocov/pull/471
### Other Changes
- chore(deps): bump golang.org/x/net from 0.35.0 to 0.36.0 by @dependabot in https://github.com/k1LoW/octocov/pull/467
- ci: update CI workflow and Go version by @k1LoW in https://github.com/k1LoW/octocov/pull/472
- chore(deps): bump the dependencies group across 1 directory with 14 updates by @dependabot in https://github.com/k1LoW/octocov/pull/473

## [v0.64.0](https://github.com/k1LoW/octocov/compare/v0.63.0...v0.64.0) - 2025-02-28
### Other Changes
- Upgrade go-github (and the dependants) and pass name option by @wreulicke in https://github.com/k1LoW/octocov/pull/463
- chore(deps): bump google.golang.org/api from 0.218.0 to 0.222.0 in the dependencies group by @dependabot in https://github.com/k1LoW/octocov/pull/462

## [v0.63.0](https://github.com/k1LoW/octocov/compare/v0.62.6...v0.63.0) - 2025-02-22
### Breaking Changes 🛠
- fix(deps): update goccy/go-yaml by @k1LoW in https://github.com/k1LoW/octocov/pull/460
### Other Changes
- chore(deps): update Go version to 1.23.6 in go.mod by @k1LoW in https://github.com/k1LoW/octocov/pull/456
- chore(deps): bump the dependencies group across 1 directory with 15 updates by @dependabot in https://github.com/k1LoW/octocov/pull/461

## [v0.62.6](https://github.com/k1LoW/octocov/compare/v0.62.5...v0.62.6) - 2025-02-03
### Other Changes
- chore: Update go directive version by @k1LoW in https://github.com/k1LoW/octocov/pull/448
- chore(deps): bump the dependencies group across 1 directory with 12 updates by @dependabot in https://github.com/k1LoW/octocov/pull/450

## [v0.62.5](https://github.com/k1LoW/octocov/compare/v0.62.4...v0.62.5) - 2025-01-12
### Other Changes
- Fix lint warn by @k1LoW in https://github.com/k1LoW/octocov/pull/441
- docs: fix a typo in Readme by @mikatuo in https://github.com/k1LoW/octocov/pull/440
- Update pkgs by @k1LoW in https://github.com/k1LoW/octocov/pull/444

## [v0.62.4](https://github.com/k1LoW/octocov/compare/v0.62.3...v0.62.4) - 2024-12-19
### Other Changes
- Update pkgs by @k1LoW in https://github.com/k1LoW/octocov/pull/433
- chore(deps): bump the dependencies group across 1 directory with 2 updates by @dependabot in https://github.com/k1LoW/octocov/pull/434

## [v0.62.3](https://github.com/k1LoW/octocov/compare/v0.62.2...v0.62.3) - 2024-11-27
### Other Changes
- chore(deps): bump github.com/cli/go-gh/v2 from 2.6.0 to 2.11.1 by @dependabot in https://github.com/k1LoW/octocov/pull/426

## [v0.62.2](https://github.com/k1LoW/octocov/compare/v0.62.1...v0.62.2) - 2024-11-25
### Other Changes
- chore(deps): bump the dependencies group across 1 directory with 16 updates by @dependabot in https://github.com/k1LoW/octocov/pull/414
- chore(deps): bump github.com/golang-jwt/jwt/v4 from 4.5.0 to 4.5.1 by @dependabot in https://github.com/k1LoW/octocov/pull/421
- chore(deps): bump the dependencies group across 1 directory with 18 updates by @dependabot in https://github.com/k1LoW/octocov/pull/425

## [v0.62.1](https://github.com/k1LoW/octocov/compare/v0.62.0...v0.62.1) - 2024-09-02
### Other Changes
- docs(README): use k1LoW/octocov-action@v1 by @azu in https://github.com/k1LoW/octocov/pull/408

## [v0.62.0](https://github.com/k1LoW/octocov/compare/v0.61.1...v0.62.0) - 2024-07-10
### Breaking Changes 🛠
- Always count by LOC when merging multiple coverage. by @k1LoW in https://github.com/k1LoW/octocov/pull/395
### Other Changes
- Fix lint warn by @k1LoW in https://github.com/k1LoW/octocov/pull/396
- chore(deps): bump google.golang.org/grpc from 1.64.0 to 1.64.1 by @dependabot in https://github.com/k1LoW/octocov/pull/393

## [v0.61.1](https://github.com/k1LoW/octocov/compare/v0.61.0...v0.61.1) - 2024-07-03
### Other Changes
- Update go version by @k1LoW in https://github.com/k1LoW/octocov/pull/389

## [v0.61.0](https://github.com/k1LoW/octocov/compare/v0.60.0...v0.61.0) - 2024-07-02
### Breaking Changes 🛠
- Update go-github-actions by @k1LoW in https://github.com/k1LoW/octocov/pull/384
### New Features 🎉
- Support wildcard paths in `coverage.paths:` by @k1LoW in https://github.com/k1LoW/octocov/pull/388
### Other Changes
- chore(deps): bump the dependencies group with 5 updates by @dependabot in https://github.com/k1LoW/octocov/pull/372
- chore(deps): bump the dependencies group with 3 updates by @dependabot in https://github.com/k1LoW/octocov/pull/375
- chore(deps): bump the dependencies group with 10 updates by @dependabot in https://github.com/k1LoW/octocov/pull/377
- Use goreleaser v2 by @k1LoW in https://github.com/k1LoW/octocov/pull/378
- chore(deps): bump the dependencies group with 4 updates by @dependabot in https://github.com/k1LoW/octocov/pull/379
- chore(deps): bump docker/build-push-action from 5 to 6 in the dependencies group by @dependabot in https://github.com/k1LoW/octocov/pull/380
- chore(deps): bump the dependencies group with 5 updates by @dependabot in https://github.com/k1LoW/octocov/pull/381
- chore(deps): bump golang.org/x/image from 0.17.0 to 0.18.0 by @dependabot in https://github.com/k1LoW/octocov/pull/382
- chore(deps): bump the dependencies group across 1 directory with 7 updates by @dependabot in https://github.com/k1LoW/octocov/pull/386

## [v0.60.0](https://github.com/k1LoW/octocov/compare/v0.59.3...v0.60.0) - 2024-05-24
### Breaking Changes 🛠
- All numbers are displayed rounded down to one decimal place. by @k1LoW in https://github.com/k1LoW/octocov/pull/371
### Other Changes
- chore(deps): bump the dependencies group with 2 updates by @dependabot in https://github.com/k1LoW/octocov/pull/363
- chore(deps): bump the dependencies group with 4 updates by @dependabot in https://github.com/k1LoW/octocov/pull/365
- Bump up go version by @k1LoW in https://github.com/k1LoW/octocov/pull/367
- chore(deps): bump the dependencies group with 7 updates by @dependabot in https://github.com/k1LoW/octocov/pull/366
- chore(deps): bump the dependencies group with 7 updates by @dependabot in https://github.com/k1LoW/octocov/pull/369

## [v0.59.3](https://github.com/k1LoW/octocov/compare/v0.59.2...v0.59.3) - 2024-04-24

## [v0.59.2](https://github.com/k1LoW/octocov/compare/v0.59.1...v0.59.2) - 2024-04-24
### Fix bug 🐛
- Fix typo by @sapuri in https://github.com/k1LoW/octocov/pull/361
### Other Changes
- chore(deps): bump the dependencies group with 6 updates by @dependabot in https://github.com/k1LoW/octocov/pull/356
- chore(deps): bump github.com/expr-lang/expr from 1.16.3 to 1.16.4 in the dependencies group by @dependabot in https://github.com/k1LoW/octocov/pull/359
- chore(deps): bump the dependencies group with 3 updates by @dependabot in https://github.com/k1LoW/octocov/pull/360

## [v0.59.1](https://github.com/k1LoW/octocov/compare/v0.59.0...v0.59.1) - 2024-04-09
### Other Changes
- chore(deps): bump the dependencies group with 5 updates by @dependabot in https://github.com/k1LoW/octocov/pull/352
- chore(deps): bump the dependencies group with 6 updates by @dependabot in https://github.com/k1LoW/octocov/pull/354
- chore(deps): bump the dependencies group with 11 updates by @dependabot in https://github.com/k1LoW/octocov/pull/355
- Update go version by @k1LoW in https://github.com/k1LoW/octocov/pull/357

## [v0.59.0](https://github.com/k1LoW/octocov/compare/v0.58.1...v0.59.0) - 2024-03-11
### Breaking Changes 🛠
- Mitigate conditions for local coverage display. by @k1LoW in https://github.com/k1LoW/octocov/pull/351
### Other Changes
- chore(deps): bump the dependencies group with 3 updates by @dependabot in https://github.com/k1LoW/octocov/pull/346
- Update go and pkg version by @k1LoW in https://github.com/k1LoW/octocov/pull/349
- Migrate to AWS SDK Go V2 by @furusax0621 in https://github.com/k1LoW/octocov/pull/348
- chore(deps): bump the dependencies group with 9 updates by @dependabot in https://github.com/k1LoW/octocov/pull/350

## [v0.58.1](https://github.com/k1LoW/octocov/compare/v0.58.0...v0.58.1) - 2024-02-26
### Fix bug 🐛
- Fix typo by @furusax0621 in https://github.com/k1LoW/octocov/pull/345
### Other Changes
- chore(deps): bump the dependencies group with 1 update by @dependabot in https://github.com/k1LoW/octocov/pull/339
- Update artifact-action by @k1LoW in https://github.com/k1LoW/octocov/pull/338
- Fix dependabot schedule by @k1LoW in https://github.com/k1LoW/octocov/pull/341
- chore(deps): bump the dependencies group with 1 update by @dependabot in https://github.com/k1LoW/octocov/pull/342
- chore(deps): bump the dependencies group with 2 updates by @dependabot in https://github.com/k1LoW/octocov/pull/343
- chore(deps): bump the dependencies group with 4 updates by @dependabot in https://github.com/k1LoW/octocov/pull/344

## [v0.58.0](https://github.com/k1LoW/octocov/compare/v0.57.0...v0.58.0) - 2024-02-14
### Breaking Changes 🛠
- Fix statement type coverage calculation by @furusax0621 in https://github.com/k1LoW/octocov/pull/327
### Other Changes
- Enable dependabot and update Go version by @k1LoW in https://github.com/k1LoW/octocov/pull/326
- chore(deps): bump docker/setup-qemu-action from 2 to 3 by @dependabot in https://github.com/k1LoW/octocov/pull/329
- chore(deps): bump docker/login-action from 2 to 3 by @dependabot in https://github.com/k1LoW/octocov/pull/330
- chore(deps): bump docker/setup-buildx-action from 2 to 3 by @dependabot in https://github.com/k1LoW/octocov/pull/331
- chore(deps): bump actions/setup-go from 4 to 5 by @dependabot in https://github.com/k1LoW/octocov/pull/332
- chore(deps): bump the dependencies group with 6 updates by @dependabot in https://github.com/k1LoW/octocov/pull/337
- chore(deps): bump actions/checkout from 3 to 4 by @dependabot in https://github.com/k1LoW/octocov/pull/333
- chore(deps): bump docker/build-push-action from 2 to 5 by @dependabot in https://github.com/k1LoW/octocov/pull/335

## [v0.57.0](https://github.com/k1LoW/octocov/compare/v0.56.4...v0.57.0) - 2024-02-08
### Breaking Changes 🛠
- Support coverage.exclude: for excluding files from coverage reports by @k1LoW in https://github.com/k1LoW/octocov/pull/323
### Other Changes
- Fix CD pipeline by @k1LoW in https://github.com/k1LoW/octocov/pull/320
- Update pkgs by @k1LoW in https://github.com/k1LoW/octocov/pull/324

## [v0.56.4](https://github.com/k1LoW/octocov/compare/v0.56.3...v0.56.4) - 2024-01-25
### Other Changes
- Update gocloc by @k1LoW in https://github.com/k1LoW/octocov/pull/318

## [v0.56.3](https://github.com/k1LoW/octocov/compare/v0.56.2...v0.56.3) - 2024-01-24
### Fix bug 🐛
- Fix path handling for Windows by @k1LoW in https://github.com/k1LoW/octocov/pull/315

## [v0.56.2](https://github.com/k1LoW/octocov/compare/v0.56.1...v0.56.2) - 2024-01-23
### New Features 🎉
- Support Windows by @k1LoW in https://github.com/k1LoW/octocov/pull/313

## [v0.56.1](https://github.com/k1LoW/octocov/compare/v0.56.0...v0.56.1) - 2024-01-22
### Other Changes
- Use github.com/chainguard-dev/git-urls v1.0.2 for fixing https://github.com/advisories/GHSA-3f2q-6294-fmq5 by @k1LoW in https://github.com/k1LoW/octocov/pull/311

## [v0.56.0](https://github.com/k1LoW/octocov/compare/v0.55.2...v0.56.0) - 2024-01-22
### New Features 🎉
- Improving readability of benchmark scores by @k2tzumi in https://github.com/k1LoW/octocov/pull/308
### Other Changes
- Bump github.com/cloudflare/circl from 1.3.3 to 1.3.7 by @dependabot in https://github.com/k1LoW/octocov/pull/309

## [v0.55.2](https://github.com/k1LoW/octocov/compare/v0.55.1...v0.55.2) - 2023-12-28
### Other Changes
- Bump github.com/go-git/go-git/v5 from 5.5.2 to 5.11.0 by @dependabot in https://github.com/k1LoW/octocov/pull/306

## [v0.55.1](https://github.com/k1LoW/octocov/compare/v0.55.0...v0.55.1) - 2023-12-19
### Other Changes
- Bump golang.org/x/crypto from 0.14.0 to 0.17.0 by @dependabot in https://github.com/k1LoW/octocov/pull/304

## [v0.55.0](https://github.com/k1LoW/octocov/compare/v0.54.6...v0.55.0) - 2023-11-29
### Breaking Changes 🛠
- mv pkg/* to ./ by @k1LoW in https://github.com/k1LoW/octocov/pull/303

## [v0.54.6](https://github.com/k1LoW/octocov/compare/v0.54.5...v0.54.6) - 2023-11-03
### Fix bug 🐛
- Identify the region of the bucket by @k1LoW in https://github.com/k1LoW/octocov/pull/301
### Other Changes
- Bump golang.org/x/image from 0.5.0 to 0.10.0 by @dependabot in https://github.com/k1LoW/octocov/pull/299

## [v0.54.5](https://github.com/k1LoW/octocov/compare/v0.54.4...v0.54.5) - 2023-10-26
### Other Changes
- Bump google.golang.org/grpc from 1.53.0 to 1.56.3 by @dependabot in https://github.com/k1LoW/octocov/pull/295

## [v0.54.4](https://github.com/k1LoW/octocov/compare/v0.54.3...v0.54.4) - 2023-10-24
### Fix bug 🐛
- `octocov ls-files` and `octocov view` should run locally as much as possible. by @k1LoW in https://github.com/k1LoW/octocov/pull/293
### Other Changes
- Make clear the error message of if section by @k1LoW in https://github.com/k1LoW/octocov/pull/292

## [v0.54.3](https://github.com/k1LoW/octocov/compare/v0.54.2...v0.54.3) - 2023-10-17
### Other Changes
- Swap table XY if custom metrics have many columns. by @k1LoW in https://github.com/k1LoW/octocov/pull/289

## [v0.54.2](https://github.com/k1LoW/octocov/compare/v0.54.1...v0.54.2) - 2023-10-12
### Other Changes
- docs: add the installation guide with aqua by @suzuki-shunsuke in https://github.com/k1LoW/octocov/pull/286
- Bump golang.org/x/net from 0.7.0 to 0.17.0 by @dependabot in https://github.com/k1LoW/octocov/pull/288

## [v0.54.1](https://github.com/k1LoW/octocov/compare/v0.54.0...v0.54.1) - 2023-10-02
### Fix bug 🐛
- Fix report of custom metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/284

## [v0.54.0](https://github.com/k1LoW/octocov/compare/v0.53.0...v0.54.0) - 2023-09-30
### Breaking Changes 🛠
- Always override existing environment variables with the prefix `OCTOCOV_` by @k1LoW in https://github.com/k1LoW/octocov/pull/282
### Fix bug 🐛
- Delete/Minimize previous comments all by @k1LoW in https://github.com/k1LoW/octocov/pull/280

## [v0.53.0](https://github.com/k1LoW/octocov/compare/v0.52.2...v0.53.0) - 2023-09-30
### Breaking Changes 🛠
- Update linter setting by @k1LoW in https://github.com/k1LoW/octocov/pull/277
### New Features 🎉
- Support `if:` section for three metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/279
### Other Changes
- Remove title if three metrics are not mesured by @k1LoW in https://github.com/k1LoW/octocov/pull/278

## [v0.52.2](https://github.com/k1LoW/octocov/compare/v0.52.1...v0.52.2) - 2023-09-29
### Other Changes
- Allow to merge no coverages reports by @k1LoW in https://github.com/k1LoW/octocov/pull/274

## [v0.52.1](https://github.com/k1LoW/octocov/compare/v0.52.0...v0.52.1) - 2023-09-24
### Other Changes
- Update JSON schema for custom metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/272

## [v0.52.0](https://github.com/k1LoW/octocov/compare/v0.51.6...v0.52.0) - 2023-09-23
### New Features 🎉
- Support metadata for custom metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/270

## [v0.51.6](https://github.com/k1LoW/octocov/compare/v0.51.5...v0.51.6) - 2023-09-06
### Fix bug 🐛
- swap fileA and fileB results because it was reversed  by @rajyan in https://github.com/k1LoW/octocov/pull/268

## [v0.51.5](https://github.com/k1LoW/octocov/compare/v0.51.4...v0.51.5) - 2023-09-06
### Fix bug 🐛
- Fix diff metrics table (panic: runtime error: invalid memory address or nil pointer dereference) by @k1LoW in https://github.com/k1LoW/octocov/pull/266

## [v0.51.4](https://github.com/k1LoW/octocov/compare/v0.51.3...v0.51.4) - 2023-09-03
### Other Changes
- Enhance validation related to custom metrics (e.g., key uniqueness) by @k1LoW in https://github.com/k1LoW/octocov/pull/264

## [v0.51.3](https://github.com/k1LoW/octocov/compare/v0.51.2...v0.51.3) - 2023-09-03
### Breaking Changes 🛠
- If the value of custom metric is determined to be an integer, the metric is displayed as an integer by @k1LoW in https://github.com/k1LoW/octocov/pull/261

## [v0.51.2](https://github.com/k1LoW/octocov/compare/v0.51.1...v0.51.2) - 2023-09-03
### New Features 🎉
- Support for multiple custom metrics from one environment variable. by @k1LoW in https://github.com/k1LoW/octocov/pull/259
### Other Changes
- Update CREDITS by @k1LoW in https://github.com/k1LoW/octocov/pull/260

## [v0.51.1](https://github.com/k1LoW/octocov/compare/v0.51.0...v0.51.1) - 2023-09-02
### Other Changes
- Add asset for linux arm64 by @k1LoW in https://github.com/k1LoW/octocov/pull/256

## [v0.51.0](https://github.com/k1LoW/octocov/compare/v0.50.1...v0.51.0) - 2023-09-02
### Breaking Changes 🛠
- Show custom metrics reports in pull requests and summaries by @k1LoW in https://github.com/k1LoW/octocov/pull/249
### New Features 🎉
- Collect custom metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/247
- Show custom metrics reports in output of `octocov` by @k1LoW in https://github.com/k1LoW/octocov/pull/252
- Add JSON Schema for custom metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/254
### Other Changes
- Add to README about custom metrics. by @k1LoW in https://github.com/k1LoW/octocov/pull/255

## [v0.50.1](https://github.com/k1LoW/octocov/compare/v0.50.0...v0.50.1) - 2023-08-22
### Fix bug 🐛
- Fix private central ( Use `?raw=true` URL ) by @k1LoW in https://github.com/k1LoW/octocov/pull/242

## [v0.50.0](https://github.com/k1LoW/octocov/compare/v0.49.0...v0.50.0) - 2023-08-21
### New Features 🎉
- Only display badges if the central mode repository is private by @k1LoW in https://github.com/k1LoW/octocov/pull/241
### Other Changes
- Add govluncheck by @k1LoW in https://github.com/k1LoW/octocov/pull/239

## [v0.49.0](https://github.com/k1LoW/octocov/compare/v0.48.0...v0.49.0) - 2023-07-19
- Support `timeout:` and set default timeout by @k1LoW in https://github.com/k1LoW/octocov/pull/237
- Update lint setting by @k1LoW in https://github.com/k1LoW/octocov/pull/238

## [v0.48.0](https://github.com/k1LoW/octocov/compare/v0.47.4...v0.48.0) - 2023-07-12
- Support `GITHUB_PULL_REQUEST_NUMBER` for detecting pull request number by @k1LoW in https://github.com/k1LoW/octocov/pull/233

## [v0.47.4](https://github.com/k1LoW/octocov/compare/v0.47.3...v0.47.4) - 2023-06-23
- Fix panic when adding codeToTestRatio for the first time by @rajyan in https://github.com/k1LoW/octocov/pull/231

## [v0.47.3](https://github.com/k1LoW/octocov/compare/v0.47.2...v0.47.3) - 2023-05-30
- Bump github.com/cloudflare/circl from 1.1.0 to 1.3.3 by @dependabot in https://github.com/k1LoW/octocov/pull/228

## [v0.47.2](https://github.com/k1LoW/octocov/compare/v0.47.1...v0.47.2) - 2023-03-14
- Fix DetectCurrentBranch by @k1LoW in https://github.com/k1LoW/octocov/pull/225

## [v0.47.1](https://github.com/k1LoW/octocov/compare/v0.47.0...v0.47.1) - 2023-02-19
- Fix CI by @k1LoW in https://github.com/k1LoW/octocov/pull/222

## [v0.47.0](https://github.com/k1LoW/octocov/compare/v0.46.0...v0.47.0) - 2023-02-18
- Update go and pkgs version by @k1LoW in https://github.com/k1LoW/octocov/pull/219
- Bump golang.org/x/net from 0.6.0 to 0.7.0 by @dependabot in https://github.com/k1LoW/octocov/pull/221

## [v0.46.0](https://github.com/k1LoW/octocov/compare/v0.45.3...v0.46.0) - 2022-11-11
- test: add case for https://github.com/antonmedv/expr expression supports by @u-yas in https://github.com/k1LoW/octocov/pull/209
- feat: customize commit message by octocov.yml by @u-yas in https://github.com/k1LoW/octocov/pull/215
- bonsai by @k1LoW in https://github.com/k1LoW/octocov/pull/216

## [v0.45.3](https://github.com/k1LoW/octocov/compare/v0.45.2...v0.45.3) - 2022-11-09
- Fix build pipeline of docker image by @k1LoW in https://github.com/k1LoW/octocov/pull/212

## [v0.45.2](https://github.com/k1LoW/octocov/compare/v0.45.1...v0.45.2) - 2022-11-09
- Fix SA1019 by @k1LoW in https://github.com/k1LoW/octocov/pull/206
- Add `badgen` command for generating SVG badge by @k1LoW in https://github.com/k1LoW/octocov/pull/210
- Fix `badgen` by @k1LoW in https://github.com/k1LoW/octocov/pull/211

## [v0.45.1](https://github.com/k1LoW/octocov/compare/v0.45.0...v0.45.1) - 2022-11-03
- Fix config central.reReport: by @k1LoW in https://github.com/k1LoW/octocov/pull/204

## [v0.45.0](https://github.com/k1LoW/octocov/compare/v0.44.1...v0.45.0) - 2022-11-03
- Support `mackerel://` datastore by @k1LoW in https://github.com/k1LoW/octocov/pull/199
- Add `central.reReport:` for re-reporting code metrics by @k1LoW in https://github.com/k1LoW/octocov/pull/201
- Fix time unit of test execution time for Mackerel by @k1LoW in https://github.com/k1LoW/octocov/pull/202
- Add doc about `central.reReport:` by @k1LoW in https://github.com/k1LoW/octocov/pull/203

## [v0.44.1](https://github.com/k1LoW/octocov/compare/v0.44.0...v0.44.1) - 2022-10-19
- Update README about `summary:` by @k1LoW in https://github.com/k1LoW/octocov/pull/194
- Fix FuzzyFindByFile by @k1LoW in https://github.com/k1LoW/octocov/pull/198

## [v0.44.0](https://github.com/k1LoW/octocov/compare/v0.43.2...v0.44.0) (2022-10-12)

* Update pkgs [#189](https://github.com/k1LoW/octocov/pull/189) ([k1LoW](https://github.com/k1LoW))
* Enable `summary:` by default in .octocov.yml generated by `octocov init` [#184](https://github.com/k1LoW/octocov/pull/184) ([k1LoW](https://github.com/k1LoW))
* Fix CI [#183](https://github.com/k1LoW/octocov/pull/183) ([k1LoW](https://github.com/k1LoW))
* Add CI status badge [#181](https://github.com/k1LoW/octocov/pull/181) ([toshi0607](https://github.com/toshi0607))

## [v0.43.2](https://github.com/k1LoW/octocov/compare/v0.43.1...v0.43.2) - 2022-10-11
- Add `*.hideFooterLink` by @k1LoW in https://github.com/k1LoW/octocov/pull/178
- [BREAKING] Fix building Config.Coverage.Paths by @k1LoW in https://github.com/k1LoW/octocov/pull/180

## [v0.43.1](https://github.com/k1LoW/octocov/compare/v0.43.0...v0.43.1) - 2022-10-10
- Fix changelog by @k1LoW in https://github.com/k1LoW/octocov/pull/175
- Should always be able to report to GitHub Actions Job Summaries by @k1LoW in https://github.com/k1LoW/octocov/pull/177

## [v0.43.0](https://github.com/k1LoW/octocov/compare/v0.42.1...v0.43.0) - 2022-10-08
- Use tagpr by @k1LoW in https://github.com/k1LoW/octocov/pull/173
- Support for inserting code metrics report to body of pull request by @k1LoW in https://github.com/k1LoW/octocov/pull/172

## [v0.42.1](https://github.com/k1LoW/octocov/compare/v0.42.0...v0.42.1) (2022-09-28)

* When only summary is used, the comment setting is nil [#171](https://github.com/k1LoW/octocov/pull/171) ([k1LoW](https://github.com/k1LoW))

## [v0.42.0](https://github.com/k1LoW/octocov/compare/v0.41.1...v0.42.0) (2022-09-18)

* Add variable `labels` [#170](https://github.com/k1LoW/octocov/pull/170) ([k1LoW](https://github.com/k1LoW))
* Add variable `is_draft` [#169](https://github.com/k1LoW/octocov/pull/169) ([k1LoW](https://github.com/k1LoW))
* Support for adding code metrics report to GitHub Actions Job Summaries [#168](https://github.com/k1LoW/octocov/pull/168) ([k1LoW](https://github.com/k1LoW))
* Allow `artifacts://` scheme [#167](https://github.com/k1LoW/octocov/pull/167) ([k1LoW](https://github.com/k1LoW))
* Use badges of https://github.com/k1LoW/octocovs [#166](https://github.com/k1LoW/octocov/pull/166) ([k1LoW](https://github.com/k1LoW))

## [v0.41.1](https://github.com/k1LoW/octocov/compare/v0.41.0...v0.41.1) (2022-09-01)

* Fix build flags in build for linux [#165](https://github.com/k1LoW/octocov/pull/165) ([k1LoW](https://github.com/k1LoW))

## [v0.41.0](https://github.com/k1LoW/octocov/compare/v0.40.1...v0.41.0) (2022-09-01)

* Fix build pipeline [#163](https://github.com/k1LoW/octocov/pull/163) ([k1LoW](https://github.com/k1LoW))
* Support collect artifacts on central mode [#162](https://github.com/k1LoW/octocov/pull/162) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Update pkgs [#160](https://github.com/k1LoW/octocov/pull/160) ([k1LoW](https://github.com/k1LoW))
* Bump up github.com/google/go-github version [#159](https://github.com/k1LoW/octocov/pull/159) ([k1LoW](https://github.com/k1LoW))
* Bump up go version [#158](https://github.com/k1LoW/octocov/pull/158) ([k1LoW](https://github.com/k1LoW))
* Git.io deprecation [#156](https://github.com/k1LoW/octocov/pull/156) ([k1LoW](https://github.com/k1LoW))

## [v0.40.1](https://github.com/k1LoW/octocov/compare/v0.40.0...v0.40.1) (2022-04-18)

* Fix artifact name [#155](https://github.com/k1LoW/octocov/pull/155) ([k1LoW](https://github.com/k1LoW))

## [v0.40.0](https://github.com/k1LoW/octocov/compare/v0.39.2...v0.40.0) (2022-04-17)

* Fix the name of storing report data in the Artifact in the case of changing the `repository:` section. [#154](https://github.com/k1LoW/octocov/pull/154) ([k1LoW](https://github.com/k1LoW))
* Separate comment for each repository name [#153](https://github.com/k1LoW/octocov/pull/153) ([k1LoW](https://github.com/k1LoW))

## [v0.39.2](https://github.com/k1LoW/octocov/compare/v0.39.1...v0.39.2) (2022-04-11)

* Fix handling of branch with slash in name [#151](https://github.com/k1LoW/octocov/pull/151) ([k1LoW](https://github.com/k1LoW))

## [v0.39.1](https://github.com/k1LoW/octocov/compare/v0.39.0...v0.39.1) (2022-04-03)

* Fix FuzzyFindByFile [#150](https://github.com/k1LoW/octocov/pull/150) ([k1LoW](https://github.com/k1LoW))

## [v0.39.0](https://github.com/k1LoW/octocov/compare/v0.38.2...v0.39.0) (2022-04-03)

* Support JaCoCo format [#149](https://github.com/k1LoW/octocov/pull/149) ([k1LoW](https://github.com/k1LoW))

## [v0.38.2](https://github.com/k1LoW/octocov/compare/v0.38.1...v0.38.2) (2022-03-16)

* Revert build environment [#147](https://github.com/k1LoW/octocov/pull/147) ([k1LoW](https://github.com/k1LoW))

## [v0.38.2](https://github.com/k1LoW/octocov/compare/v0.38.1...v0.38.2) (2022-03-16)

* Revert build environment [#147](https://github.com/k1LoW/octocov/pull/147) ([k1LoW](https://github.com/k1LoW))

## [v0.38.1](https://github.com/k1LoW/octocov/compare/v0.38.0...v0.38.1) (2022-03-13)

* When detecting prefix, only files under the working directory are targeted. [#145](https://github.com/k1LoW/octocov/pull/145) ([k1LoW](https://github.com/k1LoW))
* Fix: panic when targeting a file with no coverage data. [#144](https://github.com/k1LoW/octocov/pull/144) ([k1LoW](https://github.com/k1LoW))

## [v0.38.0](https://github.com/k1LoW/octocov/compare/v0.37.1...v0.38.0) (2022-02-19)

* [BREAKING] Remove all `enable:` section [#143](https://github.com/k1LoW/octocov/pull/143) ([k1LoW](https://github.com/k1LoW))
* When merging coverage reports, if any one of them is not a TypeLOC, it should be TypeMerged. [#142](https://github.com/k1LoW/octocov/pull/142) ([k1LoW](https://github.com/k1LoW))

## [v0.37.1](https://github.com/k1LoW/octocov/compare/v0.37.0...v0.37.1) (2022-02-11)

* [BREAKING] Revert "coverage.Gocover return LOC coverage (not statement count)" [#141](https://github.com/k1LoW/octocov/pull/141) ([k1LoW](https://github.com/k1LoW))

## [v0.37.0](https://github.com/k1LoW/octocov/compare/v0.36.0...v0.37.0) (2022-02-11)

* [BREAKING] coverage.Gocover return LOC coverage (not statement count) [#140](https://github.com/k1LoW/octocov/pull/140) ([k1LoW](https://github.com/k1LoW))

## [v0.36.0](https://github.com/k1LoW/octocov/compare/v0.35.0...v0.36.0) (2022-02-10)

* Add `octocov init` for generating .octocov.yml [#139](https://github.com/k1LoW/octocov/pull/139) ([k1LoW](https://github.com/k1LoW))
* Not shrinking report data in some datastores [#138](https://github.com/k1LoW/octocov/pull/138) ([k1LoW](https://github.com/k1LoW))

## [v0.35.0](https://github.com/k1LoW/octocov/compare/v0.34.0...v0.35.0) (2022-02-07)

* Support datastore.artifact [#137](https://github.com/k1LoW/octocov/pull/137) ([k1LoW](https://github.com/k1LoW))
* Add log [#136](https://github.com/k1LoW/octocov/pull/136) ([k1LoW](https://github.com/k1LoW))

## [v0.34.0](https://github.com/k1LoW/octocov/compare/v0.33.3...v0.34.0) (2022-02-03)

* [BREAKING] Minimize previous coverage report comments instead of deleting them [#135](https://github.com/k1LoW/octocov/pull/135) ([k1LoW](https://github.com/k1LoW))
* Add test for pkg/badge [#134](https://github.com/k1LoW/octocov/pull/134) ([k1LoW](https://github.com/k1LoW))

## [v0.33.3](https://github.com/k1LoW/octocov/compare/v0.33.2...v0.33.3) (2022-01-21)

* Fix the counting non codes [#133](https://github.com/k1LoW/octocov/pull/133) ([k1LoW](https://github.com/k1LoW))
* Fix the counting of metrics when merging. [#132](https://github.com/k1LoW/octocov/pull/132) ([k1LoW](https://github.com/k1LoW))

## [v0.33.2](https://github.com/k1LoW/octocov/compare/v0.33.1...v0.33.2) (2022-01-21)

* Fix SimpleCov parser [#131](https://github.com/k1LoW/octocov/pull/131) ([k1LoW](https://github.com/k1LoW))

## [v0.33.1](https://github.com/k1LoW/octocov/compare/v0.33.0...v0.33.1) (2022-01-16)

* Fix parallel test [#130](https://github.com/k1LoW/octocov/pull/130) ([k1LoW](https://github.com/k1LoW))

## [v0.33.0](https://github.com/k1LoW/octocov/compare/v0.32.0...v0.33.0) (2022-01-15)

* Replace io/ioutil [#129](https://github.com/k1LoW/octocov/pull/129) ([k1LoW](https://github.com/k1LoW))
* Additional commits to #127 [#128](https://github.com/k1LoW/octocov/pull/128) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Add `--report` to `octocov` command. If `--report` is specified, only that report file is loaded. [#127](https://github.com/k1LoW/octocov/pull/127) ([k1LoW](https://github.com/k1LoW))
* Update pkgs [#126](https://github.com/k1LoW/octocov/pull/126) ([k1LoW](https://github.com/k1LoW))
* Support another SimpleCov format [#125](https://github.com/k1LoW/octocov/pull/125) ([k1LoW](https://github.com/k1LoW))
* Add log for debug [#124](https://github.com/k1LoW/octocov/pull/124) ([k1LoW](https://github.com/k1LoW))

## [v0.32.0](https://github.com/k1LoW/octocov/compare/v0.31.0...v0.32.0) (2022-01-12)

* [BREAKING] If env CI is not set, `octocov` command only displays metrics [#123](https://github.com/k1LoW/octocov/pull/123) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Add `octocov migrate-bq-table` and remove option `--create-bq-table` [#122](https://github.com/k1LoW/octocov/pull/122) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Add `octocov badge` and remove `--*-badge` [#121](https://github.com/k1LoW/octocov/pull/121) ([k1LoW](https://github.com/k1LoW))

## [v0.31.0](https://github.com/k1LoW/octocov/compare/v0.30.0...v0.31.0) (2021-12-29)

* Measuring test execution time by identifying steps of GitHub Actions from timestamp of multiple coverage report files [#120](https://github.com/k1LoW/octocov/pull/120) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Support multiple coverage report files [#119](https://github.com/k1LoW/octocov/pull/119) ([k1LoW](https://github.com/k1LoW))
* Support for merging ratios [#118](https://github.com/k1LoW/octocov/pull/118) ([k1LoW](https://github.com/k1LoW))
* Support for merging coverages [#117](https://github.com/k1LoW/octocov/pull/117) ([k1LoW](https://github.com/k1LoW))
* Fix coverage count [#116](https://github.com/k1LoW/octocov/pull/116) ([k1LoW](https://github.com/k1LoW))
* Fix coverage NumStmt (Cobertura, LCOV, SimpleCov) [#115](https://github.com/k1LoW/octocov/pull/115) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Change ratio.Ratio struct [#114](https://github.com/k1LoW/octocov/pull/114) ([k1LoW](https://github.com/k1LoW))
* Fix coverage count [#113](https://github.com/k1LoW/octocov/pull/113) ([k1LoW](https://github.com/k1LoW))
* Update pkgs [#112](https://github.com/k1LoW/octocov/pull/112) ([k1LoW](https://github.com/k1LoW))

## [v0.30.0](https://github.com/k1LoW/octocov/compare/v0.29.0...v0.30.0) (2021-12-08)

* If the condition in the `*.acceptable:` section is not met, add an error message to the comment of the pull request. [#111](https://github.com/k1LoW/octocov/pull/111) ([k1LoW](https://github.com/k1LoW))
* Use os.DirFS instead of k1LoW/osfs [#110](https://github.com/k1LoW/octocov/pull/110) ([k1LoW](https://github.com/k1LoW))
* Update packages and Go [#109](https://github.com/k1LoW/octocov/pull/109) ([k1LoW](https://github.com/k1LoW))

## [v0.29.0](https://github.com/k1LoW/octocov/compare/v0.28.3...v0.29.0) (2021-11-18)

* Update `acceptable` section logic [#108](https://github.com/k1LoW/octocov/pull/108) ([k1LoW](https://github.com/k1LoW))
* Add value `is_default_branch` in the `if:` section [#107](https://github.com/k1LoW/octocov/pull/107) ([k1LoW](https://github.com/k1LoW))
* Fully implemented the github datastore. [#106](https://github.com/k1LoW/octocov/pull/106) ([k1LoW](https://github.com/k1LoW))
* Use k1LoW/go-github-client [#105](https://github.com/k1LoW/octocov/pull/105) ([k1LoW](https://github.com/k1LoW))

## [v0.28.3](https://github.com/k1LoW/octocov/compare/v0.28.2...v0.28.3) (2021-11-01)

* Fix handle of loc [#104](https://github.com/k1LoW/octocov/pull/104) ([k1LoW](https://github.com/k1LoW))

## [v0.28.2](https://github.com/k1LoW/octocov/compare/v0.28.1...v0.28.2) (2021-10-30)

* Fix the bug of getting reports for diff [#103](https://github.com/k1LoW/octocov/pull/103) ([k1LoW](https://github.com/k1LoW))

## [v0.28.1](https://github.com/k1LoW/octocov/compare/v0.28.0...v0.28.1) (2021-10-30)

* Fix root dir of Code to Test Ratio [#102](https://github.com/k1LoW/octocov/pull/102) ([k1LoW](https://github.com/k1LoW))

## [v0.28.0](https://github.com/k1LoW/octocov/compare/v0.27.1...v0.28.0) (2021-10-30)

* [BREAKING] Support code metrics for each application in the monorepo [#101](https://github.com/k1LoW/octocov/pull/101) ([k1LoW](https://github.com/k1LoW))
* Fix report comment [#100](https://github.com/k1LoW/octocov/pull/100) ([k1LoW](https://github.com/k1LoW))

## [v0.27.1](https://github.com/k1LoW/octocov/compare/v0.27.0...v0.27.1) (2021-10-28)

* Fix handle coverage.yml of Clover format [#99](https://github.com/k1LoW/octocov/pull/99) ([k1LoW](https://github.com/k1LoW))

## [v0.27.0](https://github.com/k1LoW/octocov/compare/v0.26.1...v0.27.0) (2021-10-28)

* [BREAKING] Add `central.badges.datastores:` section instead of `central.badges:` [#98](https://github.com/k1LoW/octocov/pull/98) ([k1LoW](https://github.com/k1LoW))
* Add octocov logo [#97](https://github.com/k1LoW/octocov/pull/97) ([k1LoW](https://github.com/k1LoW))

## [v0.26.1](https://github.com/k1LoW/octocov/compare/v0.26.0...v0.26.1) (2021-10-26)

* Check if a job is related to a opened pull request in CommentConfigReady() [#96](https://github.com/k1LoW/octocov/pull/96) ([k1LoW](https://github.com/k1LoW))

## [v0.26.0](https://github.com/k1LoW/octocov/compare/v0.25.0...v0.26.0) (2021-10-26)

* Add value `is_pull_request` in the `if:` section  [#95](https://github.com/k1LoW/octocov/pull/95) ([k1LoW](https://github.com/k1LoW))
* Add central.if: section [#94](https://github.com/k1LoW/octocov/pull/94) ([k1LoW](https://github.com/k1LoW))

## [v0.25.0](https://github.com/k1LoW/octocov/compare/v0.24.0...v0.25.0) (2021-10-22)

* Add comment.if: section [#93](https://github.com/k1LoW/octocov/pull/93) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] `enable: true` can be omitted if any other parameters are set. [#92](https://github.com/k1LoW/octocov/pull/92) ([k1LoW](https://github.com/k1LoW))
* fix(error): improve execution time violation message [#91](https://github.com/k1LoW/octocov/pull/91) ([rizalgowandy](https://github.com/rizalgowandy))
* Add diff.if: section [#90](https://github.com/k1LoW/octocov/pull/90) ([k1LoW](https://github.com/k1LoW))

## [v0.24.0](https://github.com/k1LoW/octocov/compare/v0.23.3...v0.24.0) (2021-10-18)

* Detect file encoding [#89](https://github.com/k1LoW/octocov/pull/89) ([k1LoW](https://github.com/k1LoW))

## [v0.23.3](https://github.com/k1LoW/octocov/compare/v0.23.2...v0.23.3) (2021-10-17)

* Fix Cloud Storage (gcs) client creation using default application credentials [#88](https://github.com/k1LoW/octocov/pull/88) ([dragon3](https://github.com/dragon3))

## [v0.23.2](https://github.com/k1LoW/octocov/compare/v0.23.1...v0.23.2) (2021-10-15)

* Fix simplecov block line [#87](https://github.com/k1LoW/octocov/pull/87) ([k1LoW](https://github.com/k1LoW))

## [v0.23.1](https://github.com/k1LoW/octocov/compare/v0.23.0...v0.23.1) (2021-10-14)

* If the prefix is ".", convert it to "". [#86](https://github.com/k1LoW/octocov/pull/86) ([k1LoW](https://github.com/k1LoW))

## [v0.23.0](https://github.com/k1LoW/octocov/compare/v0.22.2...v0.23.0) (2021-10-14)

* [BREAKING] Fix handle coverage file path [#85](https://github.com/k1LoW/octocov/pull/85) ([k1LoW](https://github.com/k1LoW))
* Fix handle filepath of cobertura  [#84](https://github.com/k1LoW/octocov/pull/84) ([k1LoW](https://github.com/k1LoW))

## [v0.22.2](https://github.com/k1LoW/octocov/compare/v0.22.1...v0.22.2) (2021-10-13)

* Fix ls-files path detection [#83](https://github.com/k1LoW/octocov/pull/83) ([k1LoW](https://github.com/k1LoW))

## [v0.22.1](https://github.com/k1LoW/octocov/compare/v0.22.0...v0.22.1) (2021-10-12)

* Fix file path relativization process of coverage [#82](https://github.com/k1LoW/octocov/pull/82) ([k1LoW](https://github.com/k1LoW))

## [v0.22.0](https://github.com/k1LoW/octocov/compare/v0.21.1...v0.22.0) (2021-10-12)

* Fix markdown table when long branch name [#81](https://github.com/k1LoW/octocov/pull/81) ([k1LoW](https://github.com/k1LoW))
* Detect root path using env `GITHUB_WORKSPACE` [#80](https://github.com/k1LoW/octocov/pull/80) ([k1LoW](https://github.com/k1LoW))

## [v0.21.1](https://github.com/k1LoW/octocov/compare/v0.21.0...v0.21.1) (2021-10-12)

* Fix nil pointer dereference when no code coverage metrics [#79](https://github.com/k1LoW/octocov/pull/79) ([k1LoW](https://github.com/k1LoW))

## [v0.21.0](https://github.com/k1LoW/octocov/compare/v0.20.1...v0.21.0) (2021-10-11)

* Add Getting Started [#78](https://github.com/k1LoW/octocov/pull/78) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Fix config [#77](https://github.com/k1LoW/octocov/pull/77) ([k1LoW](https://github.com/k1LoW))
* Fix ls-files file detection [#76](https://github.com/k1LoW/octocov/pull/76) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Change each file path in the coverage report to be relative to git root [#75](https://github.com/k1LoW/octocov/pull/75) ([k1LoW](https://github.com/k1LoW))

## [v0.20.1](https://github.com/k1LoW/octocov/compare/v0.20.0...v0.20.1) (2021-09-27)

* Fix: panic: assignment to entry in nil map [#74](https://github.com/k1LoW/octocov/pull/74) ([k1LoW](https://github.com/k1LoW))
* If `report.path:`, save the full report data [#73](https://github.com/k1LoW/octocov/pull/73) ([k1LoW](https://github.com/k1LoW))
* Add `report.path:` to save the report local path. [#72](https://github.com/k1LoW/octocov/pull/72) ([k1LoW](https://github.com/k1LoW))

## [v0.20.0](https://github.com/k1LoW/octocov/compare/v0.19.0...v0.20.0) (2021-09-22)

* Comment report using diff [#71](https://github.com/k1LoW/octocov/pull/71) ([k1LoW](https://github.com/k1LoW))
* Output code metrics report to STDOUT when octocov command is executed. [#70](https://github.com/k1LoW/octocov/pull/70) ([k1LoW](https://github.com/k1LoW))
* Add `octocov diff` [#69](https://github.com/k1LoW/octocov/pull/69) ([k1LoW](https://github.com/k1LoW))

## [v0.19.0](https://github.com/k1LoW/octocov/compare/v0.18.1...v0.19.0) (2021-09-17)

* Fix title [#68](https://github.com/k1LoW/octocov/pull/68) ([k1LoW](https://github.com/k1LoW))
* Add code coverage report of changed files to comment on pull request. [#67](https://github.com/k1LoW/octocov/pull/67) ([k1LoW](https://github.com/k1LoW))

## [v0.18.1](https://github.com/k1LoW/octocov/compare/v0.18.0...v0.18.1) (2021-09-15)

* Fix `NaN%` coverage [#65](https://github.com/k1LoW/octocov/pull/65) ([k1LoW](https://github.com/k1LoW))

## [v0.18.0](https://github.com/k1LoW/octocov/compare/v0.17.2...v0.18.0) (2021-09-15)

* Flush the block coverages from the report to handle `Error 413 (Request Entity Too Large)!!1` error. [#64](https://github.com/k1LoW/octocov/pull/64) ([k1LoW](https://github.com/k1LoW))
* Add `octocov ls-files` [#63](https://github.com/k1LoW/octocov/pull/63) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Add `octocov dump` instead of `--dump` [#62](https://github.com/k1LoW/octocov/pull/62) ([k1LoW](https://github.com/k1LoW))

## [v0.17.2](https://github.com/k1LoW/octocov/compare/v0.17.1...v0.17.2) (2021-09-13)

* Fix paintLine when TypeStmt [#61](https://github.com/k1LoW/octocov/pull/61) ([k1LoW](https://github.com/k1LoW))

## [v0.17.1](https://github.com/k1LoW/octocov/compare/v0.17.0...v0.17.1) (2021-09-13)

* Add `--report` option [#60](https://github.com/k1LoW/octocov/pull/60) ([k1LoW](https://github.com/k1LoW))
* Fix completion installation [#59](https://github.com/k1LoW/octocov/pull/59) ([k1LoW](https://github.com/k1LoW))

## [v0.17.0](https://github.com/k1LoW/octocov/compare/v0.16.0...v0.17.0) (2021-09-13)

* Added `octocov cat` to check line-by-line coverage of source code. [#58](https://github.com/k1LoW/octocov/pull/58) ([k1LoW](https://github.com/k1LoW))
* Change TypeStatement to TypeStmt [#57](https://github.com/k1LoW/octocov/pull/57) ([k1LoW](https://github.com/k1LoW))
* Include coverage per block in the report [#56](https://github.com/k1LoW/octocov/pull/56) ([k1LoW](https://github.com/k1LoW))
* Use cobra default completion [#55](https://github.com/k1LoW/octocov/pull/55) ([k1LoW](https://github.com/k1LoW))
* Fix testdata dir [#54](https://github.com/k1LoW/octocov/pull/54) ([k1LoW](https://github.com/k1LoW))
* Use github.com/k1LoW/osfs [#53](https://github.com/k1LoW/octocov/pull/53) ([k1LoW](https://github.com/k1LoW))

## [v0.16.0](https://github.com/k1LoW/octocov/compare/v0.15.2...v0.16.0) (2021-08-24)

* Support `OCTOCOV_` prefix environment variables [#52](https://github.com/k1LoW/octocov/pull/52) ([k1LoW](https://github.com/k1LoW))

## [v0.15.2](https://github.com/k1LoW/octocov/compare/v0.15.1...v0.15.2) (2021-08-24)

* Fix --create-bq-table [#51](https://github.com/k1LoW/octocov/pull/51) ([k1LoW](https://github.com/k1LoW))

## [v0.15.1](https://github.com/k1LoW/octocov/compare/v0.15.0...v0.15.1) (2021-08-24)

* Fix --create-bq-table [#50](https://github.com/k1LoW/octocov/pull/50) ([k1LoW](https://github.com/k1LoW))

## [v0.15.0](https://github.com/k1LoW/octocov/compare/v0.14.0...v0.15.0) (2021-08-18)

* Support GOOGLE_APPLICATION_CREDENTIALS_JSON [#49](https://github.com/k1LoW/octocov/pull/49) ([k1LoW](https://github.com/k1LoW))
* Add trivy-action [#48](https://github.com/k1LoW/octocov/pull/48) ([k1LoW](https://github.com/k1LoW))

## [v0.14.0](https://github.com/k1LoW/octocov/compare/v0.13.0...v0.14.0) (2021-08-09)

* Fix BigQuery query error [#47](https://github.com/k1LoW/octocov/pull/47) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Support multi datastores on central mode and change config format [#46](https://github.com/k1LoW/octocov/pull/46) ([k1LoW](https://github.com/k1LoW))
* [BREAKING] Support multi datastores and change config format. [#45](https://github.com/k1LoW/octocov/pull/45) ([k1LoW](https://github.com/k1LoW))

## [v0.13.0](https://github.com/k1LoW/octocov/compare/v0.12.1...v0.13.0) (2021-08-05)

* Support BigQuery for central.reports [#44](https://github.com/k1LoW/octocov/pull/44) ([k1LoW](https://github.com/k1LoW))
* Support datastore.bq [#43](https://github.com/k1LoW/octocov/pull/43) ([k1LoW](https://github.com/k1LoW))
* Support GCS for central.reports [#42](https://github.com/k1LoW/octocov/pull/42) ([k1LoW](https://github.com/k1LoW))
* Change datasource.Datastore interface [#41](https://github.com/k1LoW/octocov/pull/41) ([k1LoW](https://github.com/k1LoW))
* Support datastore.gcs [#40](https://github.com/k1LoW/octocov/pull/40) ([k1LoW](https://github.com/k1LoW))
* Support S3 for central.reports [#39](https://github.com/k1LoW/octocov/pull/39) ([k1LoW](https://github.com/k1LoW))
* Refactor central [#38](https://github.com/k1LoW/octocov/pull/38) ([k1LoW](https://github.com/k1LoW))
* Change datastore interface [#37](https://github.com/k1LoW/octocov/pull/37) ([k1LoW](https://github.com/k1LoW))
* Support datastore.s3 [#36](https://github.com/k1LoW/octocov/pull/36) ([k1LoW](https://github.com/k1LoW))
* Remove ghdag pkg [#35](https://github.com/k1LoW/octocov/pull/35) ([k1LoW](https://github.com/k1LoW))

## [v0.12.1](https://github.com/k1LoW/octocov/compare/v0.12.0...v0.12.1) (2021-07-02)

* Avoid incorrectly parsing other report formats. [#34](https://github.com/k1LoW/octocov/pull/34) ([k1LoW](https://github.com/k1LoW))

## [v0.12.0](https://github.com/k1LoW/octocov/compare/v0.11.0...v0.12.0) (2021-07-02)

* Support Cobertura XML format [#33](https://github.com/k1LoW/octocov/pull/33) ([k1LoW](https://github.com/k1LoW))
* Allow no code coverage report [#32](https://github.com/k1LoW/octocov/pull/32) ([k1LoW](https://github.com/k1LoW))
* Add comment.hideFooterLink section [#31](https://github.com/k1LoW/octocov/pull/31) ([k1LoW](https://github.com/k1LoW))

## [v0.11.0](https://github.com/k1LoW/octocov/compare/v0.10.0...v0.11.0) (2021-06-13)

* Update central mode report format [#30](https://github.com/k1LoW/octocov/pull/30) ([k1LoW](https://github.com/k1LoW))
* Add comment: for commenting report to pull request [#29](https://github.com/k1LoW/octocov/pull/29) ([k1LoW](https://github.com/k1LoW))

## [v0.10.0](https://github.com/k1LoW/octocov/compare/v0.9.0...v0.10.0) (2021-06-02)

* Support measure parallel/multi tests execution time [#28](https://github.com/k1LoW/octocov/pull/28) ([k1LoW](https://github.com/k1LoW))

## [v0.9.0](https://github.com/k1LoW/octocov/compare/v0.8.0...v0.9.0) (2021-05-30)

* Add push.if: section and central.push.if: section [#27](https://github.com/k1LoW/octocov/pull/27) ([k1LoW](https://github.com/k1LoW))
* Add push: for support self push badges [#26](https://github.com/k1LoW/octocov/pull/26) ([k1LoW](https://github.com/k1LoW))

## [v0.8.0](https://github.com/k1LoW/octocov/compare/v0.7.3...v0.8.0) (2021-05-26)

* Add testExecutionTime.acceptable: ( and fix typo ) [#25](https://github.com/k1LoW/octocov/pull/25) ([k1LoW](https://github.com/k1LoW))

## [v0.7.3](https://github.com/k1LoW/octocov/compare/v0.7.2...v0.7.3) (2021-05-24)

* Fix logic of detect step [#24](https://github.com/k1LoW/octocov/pull/24) ([k1LoW](https://github.com/k1LoW))

## [v0.7.2](https://github.com/k1LoW/octocov/compare/v0.7.1...v0.7.2) (2021-05-24)

* Fix log output [#23](https://github.com/k1LoW/octocov/pull/23) ([k1LoW](https://github.com/k1LoW))

## [v0.7.1](https://github.com/k1LoW/octocov/compare/v0.7.0...v0.7.1) (2021-05-24)

* Skip measuring test execution time when fail to detect test time [#22](https://github.com/k1LoW/octocov/pull/22) ([k1LoW](https://github.com/k1LoW))
* Add backoff logic to GetStepExecutionTimeByTime [#21](https://github.com/k1LoW/octocov/pull/21) ([k1LoW](https://github.com/k1LoW))

## [v0.7.0](https://github.com/k1LoW/octocov/compare/v0.6.1...v0.7.0) (2021-05-23)

* Support test execution time [#20](https://github.com/k1LoW/octocov/pull/20) ([k1LoW](https://github.com/k1LoW))
* Add gh.Gh and inject gh.Gh to datastore.Github [#19](https://github.com/k1LoW/octocov/pull/19) ([k1LoW](https://github.com/k1LoW))
* Support self git push in central mode [#18](https://github.com/k1LoW/octocov/pull/18) ([k1LoW](https://github.com/k1LoW))
* Fix option name [#17](https://github.com/k1LoW/octocov/pull/17) ([k1LoW](https://github.com/k1LoW))

## [v0.6.1](https://github.com/k1LoW/octocov/compare/v0.6.0...v0.6.1) (2021-05-12)

* Fix template of central mode [#15](https://github.com/k1LoW/octocov/pull/15) ([k1LoW](https://github.com/k1LoW))
* Fix build option [#16](https://github.com/k1LoW/octocov/pull/16) ([k1LoW](https://github.com/k1LoW))

## [v0.6.0](https://github.com/k1LoW/octocov/compare/v0.5.0...v0.6.0) (2021-05-12)

* Fix pkg/badge field names [#14](https://github.com/k1LoW/octocov/pull/14) ([k1LoW](https://github.com/k1LoW))
* [BREAKING]Support code to test ratio [#13](https://github.com/k1LoW/octocov/pull/13) ([k1LoW](https://github.com/k1LoW))

## [v0.5.0](https://github.com/k1LoW/octocov/compare/v0.4.0...v0.5.0) (2021-05-11)

* Show badge markdown link [#12](https://github.com/k1LoW/octocov/pull/12) ([k1LoW](https://github.com/k1LoW))

## [v0.4.0](https://github.com/k1LoW/octocov/compare/v0.3.1...v0.4.0) (2021-05-10)

* Support `datastore.if:` section [#11](https://github.com/k1LoW/octocov/pull/11) ([k1LoW](https://github.com/k1LoW))

## [v0.3.1](https://github.com/k1LoW/octocov/compare/v0.3.0...v0.3.1) (2021-05-10)

* Fix badge path rel [#10](https://github.com/k1LoW/octocov/pull/10) ([k1LoW](https://github.com/k1LoW))

## [v0.3.0](https://github.com/k1LoW/octocov/compare/v0.2.0...v0.3.0) (2021-05-08)

* [BREAKING] Update coverage.badge [#9](https://github.com/k1LoW/octocov/pull/9) ([k1LoW](https://github.com/k1LoW))

## [v0.2.0](https://github.com/k1LoW/octocov/compare/v0.1.1...v0.2.0) (2021-05-07)

* Add central mode [#8](https://github.com/k1LoW/octocov/pull/8) ([k1LoW](https://github.com/k1LoW))
* Enable Clover parser [#7](https://github.com/k1LoW/octocov/pull/7) ([k1LoW](https://github.com/k1LoW))
* Fix lcov does not set file name [#6](https://github.com/k1LoW/octocov/pull/6) ([k1LoW](https://github.com/k1LoW))
* Change default report path [#5](https://github.com/k1LoW/octocov/pull/5) ([k1LoW](https://github.com/k1LoW))
* Fix default datastore.github.path: [#4](https://github.com/k1LoW/octocov/pull/4) ([k1LoW](https://github.com/k1LoW))
* Use k1LoW/octocov-action [#3](https://github.com/k1LoW/octocov/pull/3) ([k1LoW](https://github.com/k1LoW))

## [v0.1.1](https://github.com/k1LoW/octocov/compare/v0.1.0...v0.1.1) (2021-05-05)

* Resolve permission error when creating a directory. [#2](https://github.com/k1LoW/octocov/pull/2) ([k1LoW](https://github.com/k1LoW))
* Fix `octocov completion` interface [#1](https://github.com/k1LoW/octocov/pull/1) ([k1LoW](https://github.com/k1LoW))

## [v0.1.0](https://github.com/k1LoW/octocov/compare/88314da64080...v0.1.0) (2021-05-04)
