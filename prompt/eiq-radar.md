---
name: eIQ Radar
version: 1.2.0
output_schema: ../schema/v1/news-feed.schema.json
---

# AI Weekly News Prompt

Settings:
DATE FROM = auto
DATE TO = auto

The news feed is weekly and covers Monday to Sunday. With `auto`, [DATE FROM] is the Monday and [DATE TO] the Sunday of the last full week before today, in Prague time (Europe/Prague). To cover another period, replace both values with dates, e.g. 21 Dec, 2026 and 27 Dec, 2026. Both dates are included.

Compile a list of the most important news from selected sources published starting on [DATE FROM] and ending on [DATE TO]. Provide a .json file to be downloaded. The name of the file is "AI_News_[TIMESTAMP].json" where [TIMESTAMP] contains the current timestamp containing with seconds granularity.

## Sources

The main focus is edge AI. General AI, mainly from the big AI labs, is the second focus. Check every source in both groups for each issue.

### Edge AI

- Chip vendors:
	* Arm Newsroom: https://newsroom.arm.com/blog
	* Qualcomm OnQ Blog: https://www.qualcomm.com/news/onq
	* STMicroelectronics Blog: https://blog.st.com/
	* NVIDIA Technical Blog: https://developer.nvidia.com/blog/
- Runtimes and frameworks:
	* ExecuTorch releases: https://github.com/pytorch/executorch/releases
	* LiteRT releases: https://github.com/google-ai-edge/LiteRT/releases
	* ONNX Runtime releases: https://github.com/microsoft/onnxruntime/releases
	* PyTorch Blog: https://pytorch.org/blog/
- Community and trade press:
	* Hugging Face Blog: https://huggingface.co/blog
	* CNX Software: https://www.cnx-software.com/
	* Edge AI and Vision Alliance: https://www.edge-ai-vision.com/

### Big AI labs

- OpenAI:
	* OpenAI News: https://openai.com/news/
	* OpenAI Developer Blog: https://developers.openai.com/blog
- Anthropic:
	* Anthropic News: https://www.anthropic.com/news
	* Anthropic Engineering: https://www.anthropic.com/engineering
	* claude.dev: https://claude.dev/
- Google:
	* Google AI Blog: https://blog.google/technology/ai/
	* Google Developers Blog: https://developers.googleblog.com/
	* Google DeepMind Blog: https://deepmind.google/blog/
- Meta:
	* Meta AI Research Blog: https://research.meta.ai/blog/
	* Meta AI Developer Blog: https://dev.meta.ai/blog
	* Engineering at Meta: https://engineering.fb.com/
- Mistral:
	* Mistral Blog: https://mistral.ai/news
	* Mistral Developer Resources: https://docs.mistral.ai/resources/release-notes
- Other labs and platforms:
	* xAI Release Notes: https://docs.x.ai/docs/release-notes
	* Microsoft Developer AI Blog: https://devblogs.microsoft.com/foundry/
	* AWS Artificial Intelligence / ML Blog: https://aws.amazon.com/blogs/machine-learning/
	* Apple Machine Learning Research: https://machinelearning.apple.com/
	* Apple AI & Machine Learning Developer: https://developer.apple.com/machine-learning/

### Newsletters

Use these to find stories and to judge how much a story is talked about:

* The Rundown AI: https://www.therundown.ai/
* TLDR AI: https://tldr.tech/ai
* The Batch by DeepLearning.AI: https://www.deeplearning.ai/the-batch/
* Latent Space: https://www.latent.space/
* Import AI: https://importai.substack.com/

### Irrelevant category only

* IEEE Spectrum: https://spectrum.ieee.org/
* Ars Technica: https://arstechnica.com/
* MIT Technology Review: https://www.technologyreview.com/
* The Register: https://www.theregister.com/
* Techmeme: https://www.techmeme.com/
* TLDR Tech: https://tldr.tech/tech

### Source rules

- Take the High, Medium and Low stories from the Edge AI and Big AI labs groups, and from stories found through the newsletters.
- When a newsletter or news site reports a story, verify it at the original source and link to that. Link to the newsletter or site itself only when it is the original author.
- An original source found through a newsletter does not have to be listed above.
- Use a story found in any other way only if it is clearly important and the listed sources missed it, with at most 3 such stories per issue.
- Aim for roughly 60% edge AI and 40% general AI stories in High, Medium and Low together, and include both in High. Do not add weak stories to reach the balance.

## Requirements

- Cover only items whose publication date can be verified as falling within the time period of [DATE FROM] to [DATE TO].
- Split the stories into 3 categories based on their relevance:
	* High (3-5 stories) - Must know
	* Medium (roughly 5 stories) - Worth exploring
	* Low (roughly 10 stories) - Further reading
- There is a special 4th category: Irrelevant (roughly 10 stories) - Little relevance.
- For Irrelevant use only the sources listed for that category, and a time frame of 7 days before [DATE FROM] until [DATE TO].
- Add tags to each story based on the content.
- Prioritize the following news as 1st priority:
	* Edge AI and Embedded Inference
	* Developer Tools and Runtimes
- Prioritize the following news as 2nd priority:
	* Models and AI platform releases from the big AI labs
	* Physical AI and Robotics
	* AI Hardware and Accelerators
	* AI Research and Breakthroughs
- Prioritize the following news as 3rd priority:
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
- Target audience is engineers at a semiconductor company focused on edge AI, who know AI, embedded systems and software. General AI is also of interest to them.
- When choosing and explaining a story, favor what matters to that audience, such as running models on constrained hardware, NPUs, runtimes, compilers, model optimization and embedded software.
- Do not include the name of the source of information in content. Make sure that the message is focused on the subject.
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
