# Morgantown Tech Wiki

A community-maintained knowledge base for the Morgantown tech community. This repository is **documentation only** (no application code)—a shared place to document guides, how-tos, tips, local tech resources, and troubleshooting notes so others can find and reuse them.

Whether you're looking for an answer or sharing something you just figured out, you're welcome here.

---

## Reading and Browsing Docs

You don't need Git or any special tools to read the wiki:

- **Browse folders on GitHub:** Click through the category folders in this repository to see what's available.
- **Use GitHub Search:** Press `/` on the repository page (or use the top search bar) to search by keyword, error message, or topic across all Markdown files.
- **Check the Index:** As pages are added, we'll link key guides and resources in the [Index](#index) section below (or a dedicated `INDEX.md`) so common topics are easy to find.

---

## Adding a New Wiki Page

All changes go through a **branch + Pull Request (PR)** so nothing gets overwritten accidentally. Pick whichever method you're more comfortable with.

### Option A: Using the GitHub Web Editor (No Git Required)

1. Navigate to the one of the six category folders where your page belongs.
2. Click **Add file** → **Create new file**.
3. Enter a filename using lowercase letters and hyphens, ending in `.md` (for example, `guides/example-topic.md`—typing `/` creates a folder automatically).
4. Write your page in Markdown.
5. Click **Commit changes...** in the top right.
6. Select **Create a new branch for this commit and start a pull request**, give the branch a short descriptive name (e.g., `add-example-topic`), and click **Propose changes**.
7. Add a brief description of what your page covers, then click **Create pull request**.

### Option B: Using Git Locally

1. Clone the repository and enter the directory:
   ```bash
   git clone https://github.com/mr6874000/MorgantownTechWiki.git
   cd MorgantownTechWiki
   ```
2. Create a new branch for your page:
   ```bash
   git checkout -b add-example-topic
   ```
3. Add your `.md` file in the appropriate one of the six category folders, preview it locally if you like, and commit your changes:
   ```bash
   git add path/to/your-page.md
   git commit -m "Add guide for example topic"
   ```
4. Push your branch and open a Pull Request on GitHub:
   ```bash
   git push -u origin add-example-topic
   ```
   Then follow the link GitHub prints (or visit the repository page) to open the PR.

---

## Editing or Fixing an Existing Page

Found a typo, outdated step, or broken link? Fixes are always appreciated:

- **Via GitHub:** Open the file you want to edit, click the **pencil icon** (Edit this file), make your changes, and choose **Create a new branch for this commit and start a pull request**.
- **Via Git:** Create a new branch from `main`, edit the file, commit, push, and open a PR.

Keep edits **small and focused** (one fix or update per PR) so they are quick to review.

---

## Folder Structure

These six folders are the wiki structure. Every new page goes in exactly one of them, in the folder that best fits its topic. Each folder has its own `README.md` describing what belongs there and listing its pages. Do not create new top-level folders or add wiki pages at the repo root—if a topic does not fit any existing folder, say so in the PR description and wait for maintainer approval before adding a new folder.

- [guides/](guides/README.md) — Step-by-step how-tos and walkthroughs
- [networking/](networking/README.md) — Routers, Wi-Fi, home labs, DNS, VPNs, and connectivity notes
- [hardware/](hardware/README.md) — Builds, repairs, peripherals, microcontrollers, and local hardware notes
- [software/](software/README.md) — Tools, OS tips, self-hosting, dev environments, and configs
- [troubleshooting/](troubleshooting/README.md) — Common errors, gotchas, and how they were solved
- [resources/](resources/README.md) — Local tech groups, learning materials, and useful reference links

### Index

> Individual pages are listed in each category folder's `README.md` (under **Pages in This Folder**). This Index is for cross-cutting or key pages only.

- *(No pages yet — open a PR to add the first one!)*

---

## Naming and Writing Conventions

- **Format:** Plain Markdown (`.md`) only.
- **Filenames:** Lowercase with hyphens, no spaces (e.g., `setup-local-dns.md`, not `Setup Local DNS.md`).
- **One topic per page:** Keep each file focused on a single subject so it's easy to search and link.
- **Clear title & intro:** Start with an `# H1` title and 1–2 sentences explaining what the page helps the reader do.
- **Code blocks:** Put commands, config snippets, and file paths in fenced code blocks (`` ``` ``) or inline code (`` ` ``).
- **Link related pages:** Use relative links (e.g., `[Related Guide](../guides/related-guide.md)`) to connect pages.
- **Credit sources:** If your guide builds on someone else's post, docs, or tool, link and credit the original source.

---

## Page Template

Copy this skeleton when starting a new page:

````markdown
# Descriptive Page Title

Short 1–2 sentence overview explaining what this page helps with and who it's for.

## Prerequisites (if any)

- Requirement or tool 1
- Requirement or tool 2

## Steps / Details

1. First step.
   ```bash
   # example command
   ```
2. Second step.

## Notes / Troubleshooting

- Common gotcha or edge case and how to handle it.

## References

- [Source or related documentation](https://example.com)
````

---

## Ground Rules

Because this is a **public** repository, please follow these rules on every contribution:

- **No secrets or credentials:** Never commit passwords, API keys, tokens, private keys, or internal IP/network credentials.
- **No personal info (PII):** Do not include private email addresses, phone numbers, home addresses, or other people's personal details without explicit permission.
- **No spam or self-promotion:** Keep content genuinely useful to the community.
- **Be accurate and honest:** Test steps when possible. If something is unverified, experimental, or might be outdated, mark it clearly at the top of the page.
- **Respect licensing and credit:** Don't copy-paste copyrighted documentation verbatim; summarize in your own words, link to the source, and credit authors.

---

## How Contributions Are Reviewed

1. When you open a Pull Request, a maintainer will review it for clarity, formatting, and the ground rules above.
2. You may get quick suggestions or questions in the PR comments—updating your branch automatically updates the PR.
3. Once approved, the maintainer will merge it into `main`.

**Tip:** Small, focused PRs (one new page or one fix) are much easier to review and merge quickly.
