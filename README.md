# Kalsify Commerce

**Storefronts, merchandising, checkout and retail operations**  
By Manprit Kalsi · Kalsify

One [Commerce skill](.claude/skills/commerce/SKILL.md) with 8 workflows for Claude Code and Codex. Start with a short brief or choose a workflow below.

## Quick start

Run in a terminal with Git and Claude Code installed and configured.

```sh
git clone https://github.com/manpritsk10/ai-commerce.git
cd ai-commerce
claude
```

Review the project before accepting workspace trust. Inside Claude Code, try this fictional example.

```text
/commerce offers A bundle lists at AED 200. Apply 20% off then a stackable 10% coupon. Cost of goods is AED 80, fulfilment AED 12 and fees 3% of the final price. Ignore tax and other costs.
```

The final price is AED 144, an effective discount of 28%. The fee is AED 4.32. Contribution after the listed costs is AED 47.68 per order. Verify stacking and rounding against the actual checkout configuration.

## Choose a workflow

| Command | Use it for | Example brief |
| --- | --- | --- |
| `/commerce catalog` | Product data quality | Review a product export before import. |
| `/commerce navigation` | Collections and filters | Organise fragrance families, formats and occasions. |
| `/commerce pdp` | Product detail pages | Rewrite a product page for a region where stock has not arrived. |
| `/commerce merch` | Merchandising | Plan a launch collection with limited stock. |
| `/commerce offers` | Promotion and bundle economics | Evaluate a two-item bundle and a stacked coupon. |
| `/commerce checkout` | Cart and checkout | Review guest checkout on mobile. |
| `/commerce operations` | Order operations | Plan a delayed shipment response. |
| `/commerce retention` | Repeat purchase | Compare repeat purchase for two mature cohorts. |

## Codex

From the fresh clone's root on macOS or Linux, run the following with Codex installed. The copy stops if this skill already exists.

```sh
mkdir -p .agents/skills && mkdir .agents/skills/commerce && cp .claude/skills/commerce/SKILL.md .agents/skills/commerce/ && codex
```

In Codex, use `$commerce help` to see the menu. To use the skill in an existing project, copy the `commerce` folder into that project's `.claude/skills/` or `.agents/skills/`. Refresh your copy when the source changes.

## Working with real projects

Set the store, market, currency, language, sales channel, product and buyer intent. Distinguish store rules from proposed changes. Use verified inventory, prices, promotion eligibility and delivery promises. Stop before any live purchase, customer message or shop change.

Use anonymised material. Keep briefs, customer data and credentials out of this public repository. External tools, live data and exports depend on the environment. The skill supplies instructions for an assistant and does not connect services on installation.

## Contribute

Fork this repository, clone your fork and create a branch. Edit `.claude/skills/commerce/SKILL.md`. Run the example above and one case with missing information. Review your changes before committing.

```sh
git diff -- .claude/skills/commerce/SKILL.md
git add .claude/skills/commerce/SKILL.md
git commit -m "Improve Commerce workflow"
git push -u origin HEAD
```

Open a pull request with the fictional input, expected result and what changed.

[Explore Kalsify Design](https://github.com/manpritsk10/ai-ux-design) · [Explore Kalsify Marketing](https://github.com/manpritsk10/ai-marketing)
