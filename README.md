# GitHub Achievement Lab

A transparent workspace for learning GitHub collaboration workflows and tracking profile achievements through genuine open-source work.

This repository is not an achievement-farming bot. Every issue, commit, pull request, review, discussion answer, and collaboration must have a real purpose and accurately represent the people who contributed.

## What this repository does

- Maintains an evidence-based reference for known GitHub profile achievements.
- Tracks which achievements are realistically obtainable, retired, staff-only, or experimental.
- Provides practical examples of issues, pull requests, reviews, GitHub Actions, and collaboration.
- Records progress without claiming an achievement until it is visible on the account's profile.

## Achievement catalog

**Catalog snapshot: 25 December 2026.** GitHub's official documentation confirms that achievements are awarded automatically, but GitHub intentionally does not publish exact eligibility criteria or a complete official catalog. The counts and thresholds below are therefore a community-maintained snapshot, not a GitHub guarantee.

The commonly documented catalog contains **15 known achievement entries**:

- **8 currently earnable on ordinary accounts**
- **3 GitHub-staff-only**
- **2 retired**
- **2 experimental/unreleased**

### Currently earnable

| Achievement | Commonly reported trigger | Known tiers |
|---|---|---|
| Pull Shark | Have pull requests merged | 2 / 16 / 128 / 1,024 merged PRs |
| Quickdraw | Close an issue or PR within five minutes of opening | Single tier |
| YOLO | Merge your own PR without a code review | Single tier |
| Pair Extraordinaire | Co-author a commit included in a merged PR | 1 / 10 / 24 / 48 qualifying PRs |
| Galaxy Brain | Have answers accepted in repository Discussions | 2 / 8 / 16 / 32 accepted answers |
| Starstruck | Own a repository that reaches the star threshold | 16 / 128 / 512 / 4,096 stars |
| Public Sponsor | Publicly sponsor an eligible open-source developer/project through GitHub Sponsors | Single tier |
| Finishing Touch | Author a merged PR that GitHub classifies as improving GitHub's own UI | 1 / 4 / 16 / 32 qualifying PRs |

Galaxy Brain is not earned through GitHub Community Discussions; it requires eligible Discussions in an individual repository. Finishing Touch is not a general-purpose badge for improving this repository: it is specifically tied to qualifying improvements to GitHub's own UI.

### Staff-only

| Achievement | Availability |
|---|---|
| Proxima Pioneer | GitHub internal Proxima proof-of-concept participation |
| Proxima Staffshipper | GitHub internal Proxima Staffship deployment |
| Proxima Staffuser | GitHub internal Proxima team onboarding |

These are not targets for ordinary public repository activity.

### Retired

| Achievement | Historical trigger | Availability |
|---|---|---|
| Arctic Code Vault Contributor | Contributed to a repository included in the 2020 Arctic Code Vault snapshot | Retired; cannot be newly earned |
| Mars 2020 Contributor | Contributed to a qualifying repository/version used for NASA's Ingenuity helicopter mission | Retired; cannot be newly earned |

### Experimental / unreleased

| Achievement | Reported concept | Availability |
|---|---|---|
| Heart On Your Sleeve | Heart reactions on GitHub | No confirmed public release |
| Open Sourcerer | Pull requests merged across multiple public repositories | No confirmed public release |

Do not treat experimental badges or their rumored thresholds as obtainable.

## Known progress for this account

This is a manually maintained record based on the account owner's confirmation. It is not an API-verified profile scrape.

| Achievement | Status |
|---|---|
| Pull Shark | Confirmed unlocked by account owner |
| Quickdraw | Confirmed unlocked by account owner |
| YOLO | Not yet confirmed |
| Pair Extraordinaire | Requires a real co-author |
| Galaxy Brain | Requires accepted answers in eligible repository Discussions |
| Starstruck | Requires genuine stars from independent users |
| Public Sponsor | Requires a real sponsorship decision |
| Finishing Touch | Not a target for this repository |

No achievement should be marked unlocked merely because an action appears to meet a community-reported trigger. Verify the badge on the profile.

## Legitimate contribution workflow

1. Identify a real documentation, tooling, testing, or maintenance problem.
2. Open an issue that describes the problem and concrete acceptance criteria.
3. Create a focused branch and implement the change.
4. Run the repository's GitHub Actions checks.
5. Open a pull request with a clear summary, rationale, and validation evidence.
6. Review the diff honestly; request or apply changes where appropriate.
7. Merge only when the change is ready and repository policy allows it.
8. Update the documentation and progress record only after verification.

### Attribution rules

A `Co-authored-by:` trailer is valid only when the named person made a substantive contribution to that commit. Use their own verified GitHub commit email, with their consent. Never invent co-authors, use alternate accounts to simulate collaboration, or add attribution solely to trigger an achievement.

### Activity integrity

- No empty or duplicate PR loops.
- No fabricated issues, reviews, discussion answers, or sponsorships.
- No bought, exchanged, or solicited-for-reward stars.
- No merging broken changes just to increment a counter.
- No claims that an achievement was unlocked before profile verification.
- No secrets, access tokens, private email addresses, or personal data in commits or logs.

## Sources and confidence

- [GitHub Docs — Profile reference / Earning Achievements](https://docs.github.com/en/account-and-profile/reference/profile-reference): official confirmation that achievements exist, are awarded automatically, and have intentionally unpublished exact criteria.
- [GitHub Profile Achievements catalog](https://github.com/christianalberto/github-profile-achievements): unofficial community-maintained inventory of active, staff-only, retired, and experimental entries and commonly reported tiers.
- [GitHub Community — achievement discussions](https://github.com/orgs/community/discussions?discussions_q=achievements): community reports and product updates. Treat individual reports as evidence, not policy.

When sources disagree, prefer GitHub's official documentation for product behavior and label unconfirmed thresholds as community-reported. Recheck this catalog before relying on it; achievements are in public preview and may change.

## Repository maintenance

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution standards. Documentation changes are checked by the [Documentation quality workflow](.github/workflows/documentation.yml).
