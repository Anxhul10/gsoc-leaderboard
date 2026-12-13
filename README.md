## Note for New Contributors

- This leaderboard uses the number of merged PRs to rank contributors. However, this is not an absolute or accurate measure of someone's contributions.
- A single PR can involve as much work as 10 smaller PRs. Similarly, contributors may provide valuable help through investigations, discussions, debugging, or suggesting solutions without merging a PR themselves.
- For example, someone might investigate an issue, share a working solution, and help another contributor turn that solution into a PR.

There is a lot more happening in open-source contributions than merged PR counts can capture. This leaderboard is only intended to provide a general overview of contributor activity, not measure the actual value of someone's contributions.

## Why was this created?

When exploring organizations for Google Summer of Code, it can be difficult to estimate:

- How active an organization is
- How many contributors are involved
- How many pull requests are being merged

This project aims to make that information easier to discover through a simple and transparent interface.

## Data Updates

Leaderboard data is updated every **24 hours**.

This update interval exists because GitHub's API has rate limits, and updating too frequently would quickly exhaust the available quota.

## Open Source & Transparency

This project is completely open source.

The source code, data collection scripts, and deployment configuration are publicly available so that anyone can inspect how the data is gathered and displayed.

Transparency is an important goal of this project.

### Getting Started

Clone the repository:

```bash
git clone https://github.com/Anxhul10/gsoc-leaderboard.git
cd gsoc-leaderboard
```

Install dependencies:

```bash
yarn
```

Start the development server:

```bash
yarn dev
```

Open:

```txt
http://localhost:3000
```

## Adding an Organization

If you would like an organization to be added to the leaderboard, please open an issue describing the organization and its source code hosting platform.

If you'd like to implement support yourself, pull requests are welcome.

## Feedback

Found a bug?

Have an idea for improvement?

Please open an issue and let us know.
