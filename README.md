<p><a href="https://github.com/benchmarked-hq/falseok"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/benchmarked-hq/falseok/main/assets/hero-dark.svg"><img src="https://raw.githubusercontent.com/benchmarked-hq/falseok/main/assets/hero-light.svg" alt="falseok: catch the 200 OK that isn't" width="920"></picture></a></p>

## Our main project: [falseok](https://github.com/benchmarked-hq/falseok)

**Catch the 200 OK that isn't.** An open-source library, for Python and JavaScript, that tells you when a scraped page that came back `200 OK` is really a block, a login wall or an empty shell, and when today's dataset quietly broke.

- **2.0% wrong verdicts** on 4,200 fresh pages. The next best of 12 tools: 7.5%.
- **1.63 ms a page.** Pure Python, zero dependencies, MIT. The npm package gives the same verdicts.
- **We use it ourselves:** every tool below runs it on each page and API answer it reads, and saves the counts with the run.
- It detects blocks. It never tries to get around them.

```bash
pip install falseok     # Python
npm install falseok     # JavaScript
```

**[The repository](https://github.com/benchmarked-hq/falseok)** · **[How it works, with the full benchmark](https://benchmarked.website/falseok/)** · **[PyPI](https://pypi.org/project/falseok/)** · **[npm](https://www.npmjs.com/package/falseok)**

## Web data tools, held to the same rule

**19 of 41 are live on the Apify Store. The other 22 are built, measured and waiting their turn.** A few more go public every evening, each one only after its numbers are in. Which ones? Watch this space.

<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/benchmarked-hq/benchmarked-hq/main/assets/horizon-dark.png"><img src="https://raw.githubusercontent.com/benchmarked-hq/benchmarked-hq/main/assets/horizon-light.png" alt="Benchmarked. Under the line: one bar per actor, our price against the most used alternative" width="920"></picture></p>

**Data tools measured against the most used alternatives on price, speed and output.**
We publish the test next to the claim: what we ran, when, on how many inputs, and what it cost.

<p><a href="https://github.com/benchmarked-hq/apify-actor-examples#find-an-actor"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/benchmarked-hq/benchmarked-hq/main/assets/categories-dark.png"><img src="https://raw.githubusercontent.com/benchmarked-hq/benchmarked-hq/main/assets/categories-light.png" alt="What we scrape: actors per category, with the median price gap to the most used alternative" width="920"></picture></a></p>

**[All 19 actors on the Apify Store](https://apify.com/benchmarked)** · **[Copy-paste examples in curl, Python and JavaScript](https://github.com/benchmarked-hq/apify-actor-examples)** · **[benchmarked.website](https://benchmarked.website)**

<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/benchmarked-hq/benchmarked-hq/main/assets/measure-dark.png"><img src="https://raw.githubusercontent.com/benchmarked-hq/benchmarked-hq/main/assets/measure-light.png" alt="How we measure: real runs, same yardstick, losses included, limits listed" width="920"></picture></p>
