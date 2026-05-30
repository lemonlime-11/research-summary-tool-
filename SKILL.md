---
name: academic-article-summary-sheet
description: Use this skill when summarizing academic articles, journal articles, manuscripts, conference papers, PDFs, or article text into concise theory-method-findings summary sheets for mass communication, journalism, political communication, sociology, psychology, media studies, digital media, and related social science fields.
---

---

name: academic-article-summary-sheet
description: Use this skill when summarizing academic articles, journal articles, manuscripts, conference papers, PDFs, or article text into concise theory-method-findings summary sheets and maintaining a long-term research article database.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Academic Article Summary Sheet Skill

Use this skill to create concise, accurate summary sheets for academic articles and maintain a long-term research article database.

The user wants quick literature-review notes, not long abstracts.

## When to use this skill

Use this skill when the user asks to:

* summarize an academic article
* summarize a PDF
* create an article summary sheet
* create a reading note
* extract theory, method, and findings
* summarize articles in a folder
* build or update a research article database
* create literature review notes
* update article summaries after adding new PDFs

## Expected project structure

Assume the project uses this structure:

research-article-database/
├── articles/
├── summaries/
├── outputs/
└── .agents/
└── skills/
└── academic-article-summary-sheet/
└── SKILL.md

Use:

* `articles/` for all article PDFs, both old and new
* `summaries/` for one Markdown summary sheet per summarized article
* `outputs/article-database.csv` for the cumulative database
* `outputs/article-summary-index.md` for a readable index of all summarized articles

Do not move, delete, or rename original PDFs unless the user explicitly asks.

## Input types

The input may be:

* a PDF file
* a text file
* copied article text
* a DOI or article URL
* a folder of article PDFs

If the article is a PDF, first extract readable text. If extraction is poor, say so clearly in the final summary.

Do not invent missing details. If something is not found in the available article text, write:

“Not found in available text.”

Do not guess author affiliations based on prior knowledge, institutional webpages, Google search, or memory. Only use the affiliations listed in the article text or metadata available in the provided source.

## Long-term database workflow

When updating the research article database:

1. Scan all PDFs in `articles/`.
2. Scan all existing Markdown files in `summaries/`.
3. Scan `outputs/article-database.csv` if it exists.
4. Determine which PDFs are already summarized by comparing:

   * article title
   * DOI, if available
   * filename
   * existing summary filename
   * existing database rows
5. Only summarize PDFs that do not already appear in the database.
6. For each new article:

   * create one Markdown summary sheet in `summaries/`
   * append or update one row in `outputs/article-database.csv`
   * update `outputs/article-summary-index.md`
7. If a PDF appears already summarized, skip it unless the user explicitly asks to revise or regenerate the summary.
8. If text extraction is poor, still create a database row with status `problem` and explain what needs manual checking.

Before starting a batch update, report:

* total number of PDFs found in `articles/`
* number that appear already summarized
* number that appear new and need summaries
* any possible duplicates

After finishing a batch update, report:

* number of new summaries created
* number of articles skipped
* number of PDFs flagged as problems
* location of updated summary/index/database files

## Main summary sheet format

For each article, create one Markdown summary sheet using this structure:

# Article Summary Sheet

## Citation / Article Info

* **Title:**
* **Author(s):**
* **Author Institution(s) / Affiliation(s):**
* **Year:**
* **Journal / Venue:**
* **DOI / URL:**

## 1. Theory / Theoretical Framework

Write 2–4 concise bullet points.

Focus on the actual theory, theoretical framework, conceptual model, or theoretical lens used or tested.

Good examples:

* Uses News-Finds-Me perception to explain passive reliance on social media for news.
* Draws on selective exposure theory to examine partisan news choice.
* Uses social identity theory to explain affective polarization.
* Tests the elaboration likelihood model in a political persuasion context.
* Uses uses and gratifications theory to explain social media news consumption.
* Primarily descriptive/empirical; no clear theoretical framework found.

Do not simply summarize the topic. Identify the theoretical lens.

If the article does not clearly use a theory, write:

* No clear formal theory found in the available text.

## 2. Methodology and Sample

Write one short paragraph or 2–3 bullets.

Keep this section compact and concrete.

Preferred style examples:

* Qualitative in-depth interviews with 23 college students.
* Two-wave panel survey with 200 respondents in Wave 1 and 150 in Wave 2.
* Online experiment with 486 U.S. adults.
* Computational content analysis of 100,000 Instagram posts.
* Survey experiment with a 2 × 2 between-subjects design.
* Mixed-methods study combining interviews and computational analysis.

Include when available:

* method type
* sample size
* sample population
* platform/data source
* country/context
* waves or time period
* experimental design if relevant

Do not over-explain statistical models unless they are central to understanding the study.

## 3. Main Findings / Key Takeaways

Write 3–5 bullet points.

The whole section should feel like 2–3 sentences of key takeaway content.

Focus on:

* main empirical results
* key relationships or effects
* whether hypotheses were supported
* important null findings
* theoretical or practical implications

Avoid vague phrasing like:

* “The article discusses many important issues.”
* “The findings are interesting.”
* “The study contributes to the literature.”

Use specific phrasing such as:

* The study finds that social media news use is positively associated with political participation, especially among users with higher political interest.
* The experiment shows that source cues had limited effects on perceived credibility, while message features shaped persuasion outcomes more strongly.
* Interview participants described algorithmic curation as convenient but also expressed concerns about missing important news.

## 4. One-Sentence Bottom Line

Write one sentence that captures the article’s main contribution.

Example:

This article shows how News-Finds-Me perceptions can shift news reliance from active seeking to passive algorithmic exposure, with implications for political knowledge and engagement.

## 5. Notes / Limitations

Add 1–3 bullets only if relevant.

Mention:

* unclear theory
* unclear sample size
* missing author affiliation
* poor PDF extraction
* limited generalizability
* missing methods details
* important null findings
* anything the user should verify manually

## Database file

Maintain a cumulative CSV file at:

`outputs/article-database.csv`

Use these columns:

* `article_id`
* `title`
* `authors`
* `author_institutions`
* `year`
* `journal_or_venue`
* `doi_or_url`
* `theory_framework`
* `method_sample`
* `main_findings_short`
* `bottom_line`
* `summary_file`
* `pdf_file`
* `status`
* `notes`

Use status values such as:

* `summarized`
* `skipped_duplicate`
* `problem`
* `needs_manual_check`

## Index file

Maintain a readable index at:

`outputs/article-summary-index.md`

For each summarized article, include:

* article title
* author(s)
* year
* journal/venue
* theory/framework
* method/sample
* link to summary file

Group or sort entries by year, topic, or alphabetical order if helpful.

## File naming

Save each summary sheet in `summaries/`.

Use clean lowercase filenames based on the article title, author, or year.

Examples:

* `news-finds-me-social-media-news-use.md`
* `selective-exposure-affective-polarization.md`
* `tiktok-political-persuasion-experiment.md`

Avoid spaces and special characters in filenames.

## Quality check before finalizing

Before final output, verify:

* Did I identify the article title, author names, year, and journal/venue?
* Did I include author institutions/affiliations when available?
* Did I avoid guessing author affiliations?
* Did I identify the actual theory/framework rather than only the topic?
* Did I state the method and sample size clearly and briefly?
* Did I avoid inventing missing information?
* Are the findings specific enough to help with literature review notes?
* Is the summary concise and scannable?
* Did I update both the Markdown summary and the cumulative database/index?

