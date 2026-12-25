# GitHub Achievement Lab

A practical workspace for learning GitHub collaboration workflows and tracking profile-achievement progress through genuine, useful work.

This repository is deliberately separate from **WAE Engine**. Achievement experiments, collaboration exercises, and GitHub workflow documentation belong here; browser-engine source code and engineering decisions remain in the WAE Engine repository.

## Operating principles

1. **Real work only.** Every issue, commit, pull request, review, and discussion must have a useful purpose.
2. **No fabricated collaboration.** A co-author must have made a real contribution and must use their own verified GitHub commit email.
3. **No activity farming.** Do not create repetitive branches, empty commits, duplicate issues, or meaningless pull requests to inflate counters.
4. **Review for quality.** A pull request should explain the problem, the change, and how it was validated.
5. **Achievement eligibility is not guaranteed.** GitHub controls award decisions and does not publish complete eligibility rules.
6. **Keep the main project clean.** This repository is a workflow lab, not a place to move WAE Engine implementation work.

## Achievement catalogue

GitHub's official documentation confirms that achievements are awarded automatically but does not publish exact eligibility criteria. The following catalogue is based on current independent research and should be treated as best-effort, not a guarantee.

### Known earnable achievements

| Achievement | Commonly reported qualifying activity | Known tiers / threshold |
|---|---|---|
| Pull Shark | Have pull requests merged | 2, 16, 128, 1,024 merged PRs |
| Starstruck | A repository you created reaches the star threshold | 16, 128, 512, 4,096 stars |
| Pair Extraordinaire | A real co-authored commit is included in a merged PR | 1, 10, 24, 48 co-authored merged PRs |
| Galaxy Brain | Answers in repository Discussions are accepted | 2, 8, 16, 32 accepted answers |
| Quickdraw | Close an issue or PR shortly after opening it | Single tier; commonly reported as under 5 minutes |
| YOLO | Merge your own PR without a review | Single tier |
| Public Sponsor | Publicly sponsor open-source work through GitHub Sponsors | Single tier |
| Finishing Touch | Contribute a qualifying improvement to GitHub's own UI | 1, 4, 16, 32 qualifying PRs |

### Not currently obtainable through ordinary repository activity

- **Heart On Your Sleeve** — reported as switched off.
- **Open Sourcerer** — reported as switched off.
- **Arctic Code Vault Contributor** — retired historical award.
- **Mars 2020 Contributor** — retired historical award.
- **Proxima Pioneer**, **Proxima Staffshipper**, **Proxima Staffuser** — GitHub staff-only.

Do not attempt to simulate any of these activities. Finishing Touch is not a general-purpose badge for polishing this repository's README or website.

## Contribution workflow

1. Open an issue describing a concrete documentation, tooling, or learning problem.
2. Create a focused branch from `main`.
3. Make a substantive change and include validation evidence.
4. Open a pull request that links the issue.
5. Review the diff and CI result before merging.
6. Merge only when the change is correct and useful.
7. Delete the feature branch after merge.

For collaboration achievements, invite an actual contributor to make and review a meaningful change. Never add a co-author trailer for someone who did not contribute.

## Progress log

This section records repository work, not achievement claims. Achievement awards must be verified on the GitHub profile itself.

- [x] Repository purpose and integrity rules documented.
- [ ] Add contribution guidelines and pull-request template.
- [ ] Add a lightweight documentation quality check in GitHub Actions.
- [ ] Complete the first focused documentation pull request.
- [ ] Enable GitHub Discussions for genuine technical Q&A, if repository settings permit.
- [ ] Invite a real collaborator for a substantive paired contribution.

## References

- [GitHub Docs: Profile reference and achievements](https://docs.github.com/en/account-and-profile/reference/profile-reference)
- [Community-maintained achievement catalogue](https://gh-achievements.vercel.app/achievements/)
- [Achievement catalogue source repository](https://github.com/Schweinepriester/github-profile-achievements)

---

**Status:** Initial repository charter. Achievement status is intentionally not claimed here.
