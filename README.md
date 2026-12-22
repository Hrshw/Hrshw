<h1 align="center">
  <a href="https://rahulshekhawat.dev/"><img src="./assets/rahul-stack.svg" width="100%" alt="Rahul Singh Shekhawat — Cloud and AI Systems Engineer, Mumbai, India" /></a>
</h1>

<p align="center">
  <a href="https://rahulshekhawat.dev/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://rahulshekhawat.dev/system-design"><strong>System design</strong></a> &nbsp;·&nbsp;
  <a href="https://rahulshekhawat.dev/insights"><strong>Writing</strong></a> &nbsp;·&nbsp;
  <a href="https://rahulshekhawat.dev/resume.pdf"><strong>Résumé</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/rahul-singh-shekhawat-hrshw/"><strong>LinkedIn</strong></a>
</p>

I'm **Rahul Singh Shekhawat**, a full-stack engineer at **Envint** in Mumbai. I use TypeScript and Python to build reporting tools and document pipelines on **AWS** and **Google Cloud (GCP)**. My side project is [**Observyze**](https://observyze.com/), where I trace AI agents, track token costs and put limits on runaway retries.

## The API returned `200 OK`. The agent was wrong.

I built Observyze because my logs could tell me how long a request took, but they couldn't tell me where an agent picked up a wrong answer.

**Try debugging this example.** A customer asks, “Can I return this jacket after 21 days?” The agent says yes. Did it look up the wrong policy, or did it misread the right one?

![Illustrative 400 ms request returning HTTP 200. Policy lookup took 68 ms, model reply 302 ms and answer check 30 ms.](./assets/observyze.svg)

<details>
<summary><strong>Inspect the trace and find the mistake</strong></summary>

| Step | What the trace captured |
| --- | --- |
| `policy.lookup` | “Returns accepted within 14 days. Exchanges accepted within 30 days.” |
| `model.reply` | “Yes, you can return the jacket within 30 days.” |
| `answer.check` | The answer contradicts the return policy. |

**Retrieval worked.** The model used the exchange window for a return. I'd add a regression test with both deadlines in the same passage and check that the agent distinguishes the two.

[How I check answers against source documents](https://rahulshekhawat.dev/insights/building-observyze-ai-observability-platform)

</details>

[Explore the Observyze demo](https://observyze.com/demo) · [How I redact sensitive data in Node.js](https://rahulshekhawat.dev/insights/observyze-llm-pipeline-audit)

## What I build at Envint

**Google Cloud · Multilingual document review**  
I built a pipeline that reviews documents in English, Hindi, Marathi and Kannada. I used Cloud Vision for OCR, Cloud Translation for non-English text and Cloud Run to host containerized services. The tricky part was keeping evidence from one facility out of another facility's report.

**AWS · Investor reporting**  
On CapitaLens, I built Node.js services that let investors track sustainability data across funds and companies. I used AWS KMS to protect each tenant's data and Gemini to extract metrics from uploaded reports.

## Projects you can explore

| Project | What I worked on |
| --- | --- |
| [**PulseGuard**](https://rahulshekhawat.dev/insights/pulseguard-realtime-monitoring-anomalies) | Tracked down a Node.js DNS bottleneck while building uptime and TLS checks with BullMQ and AWS Fargate. |
| [**SubTrackHub**](https://rahulshekhawat.dev/insights/subtrackhub-cloud-cost-optimization) | Built a subscription tracker, then added AWS usage checks to find idle EC2 instances and unattached EBS volumes. |
| [**env-secret-lock**](https://github.com/Hrshw/env-secret-lock) | Built a CLI that encrypts local environment files and blocks plaintext `.env` files before a Git commit. |
| [**Linux Wi-Fi patch**](https://github.com/Hrshw/rtl8852be-bt-coex-fix) | Traced Wi-Fi slowdowns during Bluetooth audio playback to the Realtek `rtw89` driver and packaged a tunable patch. |

<details>
<summary><strong>Why did Bluetooth headphones slow down my Wi-Fi?</strong></summary>

On a Linux laptop with a Realtek RTL8852BE, 2.4 GHz Wi-Fi slowed down when Bluetooth audio and a mouse were active together. The two radios shared an antenna, and the driver was limiting how long Wi-Fi could transmit.

I followed the driver's debug output into `coex.c` and exposed the settings I wanted to test. That let me change them without reloading the driver each time.

[Read the investigation and trade-offs](https://rahulshekhawat.dev/insights/rtl8852be-2ghz-wifi-bluetooth-coexistence-rtw89)

</details>

<details>
<summary><strong>Languages, cloud services and tools</strong></summary>

- **Languages** · TypeScript, JavaScript, Python, SQL
- **Applications** · Node.js, Express, FastAPI, React, Next.js
- **AWS** · Lambda, API Gateway, S3, ECS Fargate, DynamoDB, KMS, CloudWatch
- **Google Cloud** · Cloud Run, Pub/Sub, Cloud Storage, Vision API, Cloud Translation, Secret Manager
- **Data and AI** · PostgreSQL, MongoDB Atlas Vector Search, Redis, BullMQ, Gemini, Qwen
- **Delivery** · Docker, GitHub Actions, AWS CodePipeline, Linux

</details>

---

**What are you debugging?** [Send me a note](https://rahulshekhawat.dev/contact) about an agent that keeps retrying, a queue that keeps growing, or a bug you can't stop thinking about.
