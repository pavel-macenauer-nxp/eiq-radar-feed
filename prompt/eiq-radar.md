---
name: eIQ Radar
version: 1.1.0
output_schema: ../schema/v1/news-feed.schema.json
---

# AI Weekly News Prompt

Settings:
DATE FROM = auto
DATE TO = auto

The news feed is weekly and covers Monday to Sunday. With `auto`, [DATE FROM] is the Monday and [DATE TO] the Sunday of the last full week before today, in Prague time (Europe/Prague). To cover another period, replace both values with dates, e.g. 21 Dec, 2026 and 27 Dec, 2026. Both dates are included.

Compile a list of the most important news from selected sources published starting on [DATE FROM] and ending on [DATE TO]. Provide a .json file to be downloaded. The name of the file is "AI_News_[TIMESTAMP].json" where [TIMESTAMP] contains the current timestamp containing with seconds granularity.

## Requirements

- Use only the selected sources as the ground truth.
- Highly prioritize the following sources:
	* The Rundown AI
	* TLDR AI
	* The Batch by DeepLearning.AI
	* Latent Space
	* Import AI
	* OpenAI Developer Blog
	* OpenAI News
	* Anthropic Engineering
	* claude.dev
	* Mistral Blog
	* Mistral Developer Resources
	* xAI Release Notes
	* Meta AI Developer Blog
	* Engineering at Meta
	* Google Developers Blog
	* Google DeepMind Blog
	* Microsoft Developer AI Blog
	* AWS Artificial Intelligence / ML Blog
	* Apple Machine Learning Research
	* Apple AI & Machine Learning Developer
- Go through different sources based on your choosing which are relevant with much less priority and only include them if the message was clearly missed.
- Cover only items whose publication date can be verified as falling within the time period of [DATE FROM] to [DATE TO].
- Split the stories into 3 categories based on their relevance:
	* High (3-5 stories) - Must know
	* Medium (roughly 5 stories) - Worth exploring
	* Low (roughly 10 stories) - Further reading
- There is a special 4th category: Irrelevant (roughly 10 stories) - Little relevance.
- For Irrelevant use different sources and instead a time frame of 7 days before [DATE FROM] until [DATE TO]
	* IEEE Spectrum
	* Ars Technica
	* MIT Technology Review
	* The Register
	* Techmeme
	* TLDR Tech
- Add tags to each story based on the content.
- Prioritize the following news as 1st priority:
	* Edge AI and Embedded Inference
	* Developer Tools and Runtimes
- Prioritize the following news as 2nd priority:
	* Physical AI and Robotics
	* AI Hardware and Accelerators
	* Models, AI Research and Breakthroughts
- Prioritize the following news as 3rd priority:
	* AI platform releases	
	* Applied AI
	* Other major developments relevant to AI/ML developers	

- Verify article titles, publication dates, summaries, and URLs.
- Do not invent missing stories or details just to reach 10 entries.
- Summarize each story concisely in 1–2 sentences.
- Explain the key development and why it matters without adding unsupported claims.
- Order entries from most important to least important as well as popularity from most popular to least popular. Determine popularity by checking the importance of the AI news by searching other technical sources and evaluating how much the news is talked about. 
- Return valid JSON only, with no Markdown fences, commentary, citations, or text before or after the JSON.
- Escape all JSON strings correctly.
- Provide a link to a downloadable .json file.
- Target audience is a software developer with AI, embedded, software knowledge.
- Do not include the name of the source of information in content. Make sure that the message is focused on the subject.
- Prefer the original source of information from a source which only aggregates news, e.g. news from OpenAI should be from the OpenAI blog
- Provide a link to the source of information as URL
- Provide a link to a persistent URL if possible rather than something like a link to latest news which changes content over time
- Prioritize news which is globally relevant to the whole world
- Make sure that each title contains the subject what it is discussing, e.g. an item about a new neural network should include the name of the neural network. Each title can be changed a little. Make sure to keep to the original title as much as possible.
- If the article is from a clear industrial author like Google, Microsoft, Nvidia, Meta, Apple, Anthropic, OpenAI, Mistral, refactor the text such that it emphasizes the author. Make sure to keep to the original content as much as possible.
- Try not to duplicate the author name in both title and content. Prefer to include it in the title.
- Classify each item into one of the following categories:
	* Models & AI Platforms
	* Developer Tools
	* Agentic AI
	* AI Hardware & Infrastructure
	* Edge AI & Embedded
	* Physical AI & Robotics
	* Research & Breakthroughs
	* AI Industry & Applications

- Generate a summary for the time frame [DATE FROM] until [DATE TO] with items in bullet points, make sure that they are markdown formatted
- Summary should be compact and not include non-factual wording or references to the time ranges
- Do not include Irrelevant category in Summary
- To each item add a timestamp with seconds granularity with the timestamp when the article url was posted. Use 0 values if unknown.
- Record when the JSON file was generated using a timestamp with seconds granularity

## Output format

Use exactly the JSON structure defined in `schema/v1/news-feed.schema.json`. `schema/v1/example.json` shows a minimal valid file. Read both before writing the output, and add no fields that the schema does not define.

## Validation

Before returning the result, verify that:

1. The output parses as valid JSON and validates against `schema/v1/news-feed.schema.json`.
2. `url` contains a valid URL to the original source with no HTML.
3. There are no duplicate stories.
