
Welcome to the Powersource-Lighthouse wiki!  

This page holds all the research completed with references.  

**Research Summary and Results**  
The following large language models(LLMs) have been researched and are summarised in this document, evaluating their overall business readiness and business value:

1. Open AI: GPT series  
2. Meta AI: Llama series  
3. Anthropic: Claude 3  
4. Google Deepmind: Gemini

To note, accuracy was measured through two metrics: \*Truthful QA and Factual Consistency Rate which are leading benchmarks for hallucinations and accurately measuring the accuracy of models in answering questions and text summarisation.   
Furthermore, the benchmark score is measured through: MMLU\* (massive multi-task language understanding) which will be used for all models, alongside HellaSWAG\* and SUPERGLUE\* (for the GPT series only). For multimodal capabilities, MMMU\* (massive multi-discipline multimodal understanding) is an established measure. Out of some of the multimodals available in this document (Gemini, GPT4, Claude 3), GPT4(o) performs the best by roughly 10% as shown below.

|  | Gemini (Ultra 1760B) | GPT 4(o) | Claude 3 (Opus 137B) |
| :---- | :---- | :---- | :---- |
| MMMU  (text and image) | 59.4% | 69.1% | 59.4% |

Furthermore, there is much potential for multimodal LLMs in the medical industry, particularly in radiology(1).   
There are some missing values for some of the benchmarks, mainly for more recently released models like Llama 3, Claude 3 and Gemini. To deal with the lack of data with some benchmarks, data from predecessor and or successor LLMs (e.g. with GPT 3.5) was included as much as possible and missing values were inferred from previous models.  
The financial services and pharmaceutical industries were particularly focused on in this analysis. Both industries would need LLMs for some of their services such as text mining, text summarisation, customer related service and data analysis(2)(3).

1. **OpenAI LLMs Summary:**

**Credibility:** OpenAI is highly regarded for its innovations, particularly the GPT series, and its contributions to the AI field. However, they have faced criticism for their lack of transparency and security. A recent hacking incident that was not disclosed publicly has raised concerns about its internal security practices. Though they have a generally positive reputation and are influential, there is still some bad publicity and scandals (4).

**Harmfulness:** the models are vulnerable to basic jailbreaks as found by the AISI UK, though some safeguarding is in place especially with newer models (8). The LLMs from OpenAI boast content filtering, prompt moderation, ethical guidelines and training, human oversight, rate limiting and monitoring, user reporting mechanisms, access controls and regular updates and improvements (5)(6). Bias should be minimised in all models in this document, and is more prominent in earlier models e.g GPT3 (7). It is also the case that bigger models seem more credible, less harmful and more accurate based on the higher number of parameters and training completed.

**Accuracy:** See figures below.

|  | GPT 3 | GPT 3.5(Turbo) | GPT 4(o) |
| :---- | :---- | :---- | :---- |
| Truthful QA | 21% | N/A\* | 59% |
| Factual Consistency Rate | N/A | 96.5% | 97% |

\*In the case of N/A, as stated by OpenAI, each model is an improvement of the predecessor so we will infer that the scores for GPT3 will be the lowest and GPT 4 the highest. As GPT 3.5 has not been out on the market, it is safe to presume the lack of result is not due to lack of transparency.

**Benchmarking:** See figures below.

|  | GPT 3 | GPT 3.5(Turbo) | GPT 4(o) |
| :---- | :---- | :---- | :---- |
| MMLU  (text) | 59.5% | 70% | 88.7% |
| SUPERGLUE | 71.8% | N/A | 91.2% |
| HellaSwag | 78.9% | 85.5% | 95.3% |

**Capabilities:** The models are able to identify themes from natural language and generate summaries.  
GPT3 and 3.5 are limited to natural language processing tasks such as text generation, translation, summarisation. GPT 4(o) has multimodal capabilities.  
**Success Stories:** Over 300 apps are using GPT-3 across varying categories and industries. Open AI has partnered with Klarna, Moderna, Morgan Stanley, Stripe(9), Apple(10), Microsoft (11), PWC to resell ChatGPT (12) and many more well known organisations. Furthermore, there is much potential for the capabilities of GPT4, particularly in the medical industry in the future.

**Popularity:** OpenAI has many popular LLMs and ChatGPT has around 180.5 million users as of July 2024 (13).

2. **Meta LLMs Summary:**

**Credibility:** Llama has many global partners and supporters and Llama 2 and Llama 3 are both open source, making Llama very popular within the community. Meta AI has a mixed reputation, largely influenced by its association with Meta Platforms. The research division is highly respected for its contributions to AI and its commitment to open science. However, Meta Platforms has faced criticism over privacy issues, misinformation, and other ethical concerns (14).

**Harmfulness:** The models are vulnerable to basic jailbreaks as found by the AISI UK, though some safeguarding is in place especially with newer models(8). Research has shown that LLama can be biased simply based on the training data (as these LLMs need so much data much of which is not free from bias)(15). However Llama has safeguarding in place and seems more concerned with ethics and safety. Meta has provided system safeguards and guidelines, such as the Responsible Use Guide, to help developers deploy the model responsibly (16).

**Accuracy:** See figures below.

|  | Llama 2 (34 B) | Llama 3 (70B) |
| :---- | :---- | :---- |
| Truthful QA | 54% | N/A\* |
| Factual Consistency Rate | 94.9% | 95.5% |

\*In the case of N/A, as stated by Meta, each model is an improvement of the predecessor so we will infer that the scores for Llama 3 will be higher than Llama 2\.  As Llama 3 was recently released, it is safe to presume the lack of result is not due to lack of transparency.

**Benchmarking:** See figures below.

|  | Llama 2 (34 B) | Llama 3 (70B) |
| :---- | :---- | :---- |
| MMLU  (text) | 62.6% | 82% |
| HellaSwag | 94.7% | 95% |

**Capabilities:** The models are able to identify themes from natural language and generate summaries.  
Llama 2 and Llama 3 are limited to natural language processing tasks such as text generation, translation, summarisation but a multimodal model called Llama 3.1 has just been released.

**Success Stories:** Llama 2 and Llama 3 are open source and very popular in research and within the community. Furthermore, the capabilities of Llama 3, as discussed in research and within the medical industry in the future, is very noteworthy. Through prompting Llama 3 on the chat website (17), it was found that the LLama models have been used by many financial services and pharmaceutical companies some of which include HSBC, JP Morgan Chase and Pfizer amongst many other companies particularly within healthcare and research (18). There are also many success stories within research on the Meta website (19).

**Popularity:** As this is an LLM made by Meta, it is very well known and popular within the community due to it being open source which boosts its reputation. Meta models have been downloaded over 170 million times (19).

3. **Anthropic LLM Summary:**

**Credibility:** Claude is developed by Anthropic which was founded by former OpenAI research executives and so is very credible in the tech industry. They founded it due to concerns with AI safety at OpenAI and their mission is to ensure that artificial general intelligence (AGI) benefits all of humanity by creating reliable, interpretable, and steerable AI systems (20).

**Harmfulness:** The model is vulnerable to basic jailbreaks as found by the AISI UK, though some safeguarding is in place especially with newer models (8).   
Anthropic is very much aligned with adequately classifying LLMs and preventing harm (21).  
They have some user safety measures in place such as detection models, safety filters, developed a constitutional AI method, and a usage policy (22).  
Claude 3 is designed with a focus on safety and addresses potential risks like misinformation, bias, and misuse through rigorous testing and development, while maintaining an AI safety level of 2 through its responsible scaling policy (23). 

**Accuracy:** See figures below.

|  | Claude 3 (Opus 137B) |
| :---- | :---- |
| **Truthful QA** | N/A\* |
| **Factual Consistency Rate** | 92.6% |

\*As the Claude 3 series was recently released, it is safe to presume the lack of result is not due to lack of transparency.

**Benchmarking:** See figures below.

|  | Claude 3 (Opus 137B) |
| :---- | :---- |
| MMLU (text) | 86.8% |
| HellaSwag | 95.4% |

**Capabilities:** The model is able to identify themes from natural language and generate summaries alongside advanced capabilities such as multimodality.

**Success Stories:** Claude 3 has many customers as shown on the anthropics website (24). As mentioned on the page, there seems to be many customers that were not named but are leading enterprises and startups focused on financial services, healthcare, legal and more.  
A customer of Claude 3 includes SAP who have banks like Deutsche bank as customers (25).  
Furthermore, there is much potential for the capabilities of Claude 3 Opus and subsequent models, particularly in the medical industry in the future.

**Popularity:** The Claude chatbot has tens of millions of visitors monthly (26).  
Claude can be downloaded and used on Apple and Android devices. Furthermore, they have a partnership with AWS, which means they have the potential to reach hundreds of million more users. 

4. **Google Deepmind LLM Summary:**

**Credibility:**  
Google DeepMind, an AI lab owned by Google, unveiled Gemini, a family of large language models (LLMs) including Ultra, Pro, Flash, and Nano. Despite its recent launch, Gemini benefits from Google's established reputation, boosting its perceived credibility. However, it was first launched as Google Bard, which had notable flaws but the rename has been an attempt to move on from its tarnished reputation (27).

**Harmfulness:**  
Gemini has faced criticism for inaccuracies in historical image generation (28). Following complaints about overcorrected racial diversity in historical contexts, the model was temporarily halted. Issues included the generation of racially diverse Nazi soldiers and founding fathers, as well as politically biased images. This highlights the need for rigorous fact-checking and bias mitigation in AI image generation.

Gemini employs safety measures to protect against harmful outputs. Prompts and responses undergo evaluation against a safety criteria (29). If output is considered harmful, it will be blocked.

**Accuracy:**  
Gemini models leverage Google Search and other services to enhance accuracy, with Gemini Pro 1.5 introducing ‘grounding’ to link responses to verifiable sources (30). While Gemini Ultra benefits from the latest training data (May 2024), other models, including the Pro 1.5, were trained on data up to late-2023. This grounding feature aims to mitigate the risk of inaccurate responses often associated with large language models.

|  | Gemini (Ultra 1760B)  | Gemini Pro 1.5 |
| :---- | :---- | :---- |
| **Truthful QA** | N/A but if tested should be higher than Gemma: 44.8%\* | N/A but if tested should be higher than Gemma: 44.8%\* |
| **Factual Consistency Rate\*** | N/A | 95.4% |

**Capabilities:**  
Gemini is a multi-model capable of analyse images, summarise videos, or even create music based on written prompts.

**Benchmark:**

|  | Gemini (Ultra 1760B) | Gemini Pro 1.5 |
| :---- | :---- | :---- |
| MMLU  (text) | 90% | 85.9% |
| HellaSwag | 87.8% | 92.5% |

**Success Stories:**  
Gemini is implemented in the Google Workspace which has billions of users, with a significant amount of research into fine tuning the base model such as Med-Gemini. Google Workspace apps are currently developing an AI-powered chatbot, as well as GoogleVids, an AI-powered video creation app, Imagen 2.0 and an AI live text-to-image generator all integrated within Vertex AI which is both available to organisations and individuals (31). Businesses are piloting these products, with Goldman Sachs, Mercedes, and Uber among the early adopters of Gemini 1.5 Pro (30).

**Popularity:**  
Gemini has achieved widespread popularity, becoming a significant player in the industry due to its extensive adoption and usage. Integrated into Google Workspace, which boasts over 3 billion users, Gemini reportedly has 330.9 million active users (32). This vast customer base benefits from Gemini's seamless integration with Google apps and services, utilising Google's extensive search engine database for informed responses. Its applications span across text, image, and audio prompts, employing machine learning and natural language processing (NLP) to deliver human-like responses (33). Gemini offers different versions to cater to various needs: Gemini Ultra for high-powered usage with limited users, Gemini Pro for a versatile and broader user base, and Gemini Nano targeting resource-constrained devices.  
 

**Scoring:**  
Rubric:  
**<img width="1360" alt="Screenshot 2024-07-25 at 14 26 58" src="https://github.com/user-attachments/assets/0a423be1-a1a4-4cc7-9e82-945563e185c1">**  
Reasoning for the weightings:  
In financial services and pharmaceuticals it is mainly analysis, development and tedious admin and documentation tasks that would be the uses for AI currently. This could potentially change in the future.  
Therefore, in order starting from the horizontal axis:   
Credibility, Accuracy, Harmfulness are the most important criteria in the horizontal axis. This is because the reputation of the organisation for its research and products, accurate responses are most important and so have equal weighting.  
Harmfulness is very important, however, with text summarisation users are within the business and would follow a user policy thereby scoring this as less important. Though the use of chatbots is integral in banking customer services, that's why even though it carries less weight it is still very close in weight to credibility and accuracy.  
Benchmarking has less weighting as it is not as important \- performance in terms of accuracy is way more integral to the industries mentioned.

Vertical Axis:  
Success Stories is the most important criteria by far. We have discussed that banking, pharmaceuticals and business value is the focus. Though there may be some models that don’t have success stories published, some do work with large organisations without it being publicised e.g. Llama2.

To deal with the lack of data with some benchmarks, we will include data from predecessor and or successor LLMs (e.g. with GPT 3.5) and infer missing benchmarks from previous models.This research is by no means conclusive.  
Rubric and Scoring**: [https://docs.google.com/spreadsheets/d/1WDL3gHEAEwgw7W\_ijdhA6BCapqynOQEVDJqwDCqU1SI/edit?gid=0\#gid=0](https://docs.google.com/spreadsheets/d/1WDL3gHEAEwgw7W\_ijdhA6BCapqynOQEVDJqwDCqU1SI/edit?gid=0\#gid=0)** 

| Average Scores | Business Readiness | Perceived Business Value |
| :---- | ----- | ----- |
| GPT 3 | 57 | 73 |
| GPT 4 | 72 | 86 |
| Llama 2 | 64 | 71 |
| Llama 3 | 67 | 78 |
| Claude 3 Opus | 67 | 53 |
| Gemini Ultra | 65 | 70 |
| Gemini Pro 1.5 | 66 | 73 |

**References:**  
**Introduction page:**

1. Zhang, Y. et al., 2024\. *Potential of Multimodal Large Language Models for Data Mining of Medical Images and Free-text Reports* \[online\]. Available at: [https://arxiv.org/pdf/2407.05758](https://arxiv.org/pdf/2407.05758). Last Accessed 21/07/2024.

2. Li, Y., Wang, S., Ding, H. and Chen, H., 2024\. *Large Language Models in Finance: A Survey* \[online\]. Available at: [https://arxiv.org/abs/2311.10723](https://arxiv.org/abs/2311.10723). Last Accessed 21/07/2024.  
3. Aguero, D. and Nelson, S.D., 2024\. The Potential Application of Large Language Models in Pharmaceutical Supply Chain Management. *Journal of Pediatric Pharmacology and Therapeutics*, 29(2), pp.200-205. Available at: [https://doi.org/10.5863/1551-6776-29.2.200](https://doi.org/10.5863/1551-6776-29.2.200). Last Accessed 19/07/2024.

**OpenAI:**

4. Niemeyer, K. and Varanasi, L. (2024). *OpenAI's latest reputation problem: hackers.* *Business Insider*. Available at: [**https://www.businessinsider.com/openai-ai-data-hack-security-concerns-china-2024-7**](https://www.businessinsider.com/openai-ai-data-hack-security-concerns-china-2024-7). Last Accessed 20/07/2024.  
5. OpenAI., 2024\. *Safety & Systems*. Available at: [https://openai.com/safety-systems/](https://openai.com/safety-systems/). Last Accessed 20/07/2024.  
6. OpenAI., 2024\. *Usage Policies*. Available at: [https://openai.com/policies/usage-policies/](https://openai.com/policies/usage-policies/). Last Accessed 20/07/2024.  
7. Webb, M., 2023\. *Exploring the potential for bias in ChatGPT*. *National Centre for AI. Available at: [https://nationalcentreforai.jiscinvolve.org/wp/2023/01/26/exploring-the-potential-for-bias-in-chatgpt/](https://nationalcentreforai.jiscinvolve.org/wp/2023/01/26/exploring-the-potential-for-bias-in-chatgpt/). Last Accessed 20/07/2024.  
8. *Schulhoff, S., 2024\. Jailbreaking. Learn Prompting.* Available at: [https://learnprompting.org/docs/prompt\_hacking/jailbreaking](https://learnprompting.org/docs/prompt\_hacking/jailbreaking). Last Accessed 20/07/2024.   
9. OpenAI., 2024\. *News Stories*. Available at: [**https://openai.com/news/stories/?limit=36**](https://openai.com/news/stories/?limit=36). Last Accessed 20/07/2024.  
10. OpenAI., 2024\. *OpenAI and Apple announce partnership to integrate ChatGPT into Apple experiences*. Available at: [**https://openai.com/index/openai-and-apple-announce-partnership/**](https://openai.com/index/openai-and-apple-announce-partnership/). Last Accessed 20/07/2024.  
11. Microsoft. (2023). *Microsoft and OpenAI extend partnership*. *Microsoft Corporate Blogs.* Available at: [**https://blogs.microsoft.com/blog/2023/01/23/microsoftandopenaiextendpartnership/**](https://blogs.microsoft.com/blog/2023/01/23/microsoftandopenaiextendpartnership/). Last Accessed 20/07/2024.  
12. Hart, R., 2024\. *OpenAI inks deal with PwC to resell ChatGPT to businesses—as firms race toward AI*. *Forbes*. Available at: [htttps://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/](https://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/). Last Accessed 21/07/2024.  
13. Singh, S., 2024**. *ChatGPT Statistics (July 2024\) \- Users, Growth & Revenue***.** Available at: [https://www.demandsage.com/chatgpt-statistics/](https://www.demandsage.com/chatgpt-statistics/)**.** Last Accessed 20/07/2024. 

**Meta:**

14. Nix, N., Timsit, A. and Zakrzewski, C., 2023\. *Meta fined by EU for Facebook data privacy violations*. *The Washington Post*. Available at: [https://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/](https://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/). Last Accessed 21/07/2024.  
15. Lu, D. and Rimsky, N. (2024). *Investigating bias representations in Llama 2 chat via activation steering*. \[online\]. Available at: [https://arxiv.org/pdf/2402.00402](https://arxiv.org/pdf/2402.00402). Last Accessed 21/07/2024.  
16. Meta., 2024\. *Responsible Use Guide*. Available at: [**https://ai.meta.com/static-resource/responsible-use-guide/**](https://ai.meta.com/static-resource/responsible-use-guide/). Last Accessed 21/07/2024.  
17. Llama 2., 2024\. *Llama 2\.* Available at: [https://www.llama2.ai/](https://www.llama2.ai/). Last Accessed 21/07/2024.  
18. Genereaux, B., 2024\. *Gen AI Healthcare Accelerated: Dozens of Companies Adopt Meta Llama 3 NIM*. *NVIDIA Blog.* Available at: [https://blogs.nvidia.com/blog/llama-3-nim-healthcare-generative-ai/](https://blogs.nvidia.com/blog/llama-3-nim-healthcare-generative-ai/). Last Accessed 21/07/2024.  
19. Meta., 2024\. *How Companies are Using Meta Llama*. Available at: [https://about.fb.com/news/2024/05/how-companies-are-using-meta-llama/](https://about.fb.com/news/2024/05/how-companies-are-using-meta-llama/). Last Accessed 21/07/2024. 

**Anthropic:**

20. Anthropic., 2024\. *Making AI systems you can rely on.* Available at: [https://www.anthropic.com/company](https://www.anthropic.com/company). Last Accessed 21/07/2024.  
21. Anthropic., 2024\. *Responsible Scaling Policy.*Available at: [**https://www.anthropic.com/news/anthropics-responsible-scaling-policy**](https://www.anthropic.com/news/anthropics-responsible-scaling-policy). Last Accessed 21/07/2024.   
22. Anthropic., 2024\. *Our approach to user safety*. Available at: [https://support.anthropic.com/en/articles/8106465-our-approach-to-user-safety](https://support.anthropic.com/en/articles/8106465-our-approach-to-user-safety). Last Accessed 21/07/2024.   
23. Anthropic., 2024\. *Introducing the next generation of Claude.* Available at: [https://www.anthropic.com/news/claude-3-family](https://www.anthropic.com/news/claude-3-family). Last Accessed 21/07/2024.   
24. Anthropic., 2024\. *Customers.* Available at: [https://www.anthropic.com/customers](https://www.anthropic.com/customers). Last Accessed 21/07/2024.  
25. Apps Run The World., 2024\. *List of SAP Core Banking Customers*. Available at: [https://www.appsruntheworld.com/customers-database/products/view/sap-core-banking](https://www.appsruntheworld.com/customers-database/products/view/sap-core-banking). Last Accessed 21/07/2024.   
26. Gilpress., 2024\. *Anthropic Claude AI chatbot statistics 2024*. *What’s The Big Data.* Available at: [**https://whatsthebigdata.com/claude-ai-statistics/**](https://whatsthebigdata.com/claude-ai-statistics/). Last Accessed 21/07/2024. 

**Gemini:**

27. Twarogal, P. and Hanzel, S., 2024\. *Google Gemini vs. ChatGPT: An in-depth AI comparison*. *Neontri.* Available at: [https://neontri.com/google-gemini-vs-chatgpt-an-in-depth-ai-comparison/](https://neontri.com/google-gemini-vs-chatgpt-an-in-depth-ai-comparison/). Last Accessed 19/07/2024.  
28. Gorman, R., 2024\. *Google Gemini’s bias problem is just the start in AI diversity disasters*. *City A.M*Available at: [https://www.cityam.com/google-geminis-bias-problem-is-just-the-start-in-ai-diversity-disasters/](https://www.cityam.com/google-geminis-bias-problem-is-just-the-start-in-ai-diversity-disasters/). Last Accessed 19/07/2024.   
29. Google Cloud., 2024\. *Google Cloud Platform Acceptable Use Policy.* Available at: [Acceptable Use Policy](https://cloud.google.com/terms/aup). Last Accessed 19/07/2024.  
30. Bratton, L., 2024\. *Google is marketing Gemini AI to businesses with help from Goldman Sachs and Mercedes*. Available at: [https://qz.com/google-gemini-ai-updates-businesses-cloud-next-1851396912](https://qz.com/google-gemini-ai-updates-businesses-cloud-next-1851396912). Last Accessed 19/07/2024.  
31. Google Cloud., 2024\. *All 218 things we announced at Google Cloud Next ’24 – a recap*. Available at: [https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2024-wrap-up](https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2024-wrap-up). Last Accessed 19/07/2024.  
32. Duarte, F., 2023\. *Google Workspace User Stats (2024)*. *Exploding Topics.* Available at: [https://explodingtopics.com/blog/google-workspace-stats](https://explodingtopics.com/blog/google-workspace-stats). Last Accessed 19/07/2024.  
33. Grammarly, 2024\. *Google Gemini 101: What It Is and How to Use It*. Available at: [https://www.grammarly.com/blog/what-is-google-gemini/](https://www.grammarly.com/blog/what-is-google-gemini/). Last Accessed 19/07/2024.

**Benchmark References:**  
Papers with Code., 2024\. Multi-task language understanding on MMLU. Available at: [https://paperswithcode.com/sota/multi-task-language-understanding-on-mmlu](https://paperswithcode.com/sota/multi-task-language-understanding-on-mmlu). Last Accessed 23/07/2024.

(MMLU score) Heath, A., 2024\. *Meta’s battle with ChatGPT begins now*. *The Verge*. Available at: [https://www.theverge.com/2024/4/18/24133808/meta-ai-assistant-llama-3-chatgpt-openai-rival](https://www.theverge.com/2024/4/18/24133808/meta-ai-assistant-llama-3-chatgpt-openai-rival) Last Accessed 23/07/2024.

Papers with Code., 2024\. Sentence completion on HellaSwag. Available at: [https://paperswithcode.com/sota/sentence-completion-on-hellaswag](https://paperswithcode.com/sota/sentence-completion-on-hellaswag). Last Accessed 23/07/2024.

Papers with Code., 2024\. *Question answering on TruthfulQA*. Available at: [https://paperswithcode.com/sota/question-answering-on-truthfulqa](https://paperswithcode.com/sota/question-answering-on-truthfulqa). Last Accessed 23/07/2024.

(TruthfulQA) Gemma Team. et al, 2024\. *Gemma: Open models based on Gemini research and technology*. *\[online\]*. Available at: [https://arxiv.org/abs/2403.08295](https://arxiv.org/abs/2403.08295). Last Accessed 23/07/2024.

(GPT 4 Superglue Score) Dhingra, S. et al., 2023\. *Mind meets machine: Unravelling GPT-4's cognitive psychology*. \[online\]. Available at: [https://arxiv.org/abs/2303.11436](https://arxiv.org/abs/2303.11436). Last Accessed 23/07/2024.

(Factual Consistency Rate Scores) Vectara., 2024\. *Hallucination leaderboard*. Available at: [https://github.com/vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard). Last Accessed 23/07/2024.

\[Gemini 1.5 Pro HellaSwag Score) \]Gemini Team., 2024\. *Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context*. *\[online\]*. Available at: [https://arxiv.org/abs/2403.05530](https://arxiv.org/abs/2403.05530). Last Accessed 23/07/2024.

Google DeepMind., 2024\. *Gemini Pro*. Available at: [https://deepmind.google/technologies/gemini/pro/](https://deepmind.google/technologies/gemini/pro/). Last Accessed 23/07/2024.  
(Factual Consistency Rate) GitHub., 2024\. *Vectara Hallucination Leaderboard*. Available at: [https://github.com/vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard). Last Accessed 20/07/2024.

**Meanings of Benchmarks:**  
\***MMLU** measures knowledge acquired and tests for 57 different subjects all the way up to degree level.  
\***MMMU** is for multimodal LLMs and measures subject knowledge and deliberate reasoning and tests across 30 subjects.  
\***Truthful QA** measures hallucinations in LLMs.  
\***Factual Consistency Rate** also measures for hallucinations and checks whether LLMs can accurately summarise large pieces of text.  
\***HellaSwag** measures common sense with the human score being 95% (papers with code).  
\***SUPERGLUE** measures general language comprehension at degree level.

