# EX-02 Cross-Platform Prompting: Evaluating Diverse Prompt Engineering Techniques in AI-Powered Text Summarization

**NAME :** Srinivasan S
**REG NO :** 212224220105

---

## AIM
To design and compare five prompt structures (Basic, Role, Context, Constraint, and Output Format) on three AI platforms (ChatGPT, Google Gemini, and Claude) for the task of text summarization, and to find out how each added element improves the quality, control, and consistency of the result.

## Scenario
You are part of the content team of an online learning app that gives undergraduate students quick revision notes. Your task is to summarize a short technical article, **"The Basics of Cloud Computing"**, starting from a plain prompt and improving it step by step until the output is short, accurate, and ready to use in the app.

The summaries are judged on:

- Accuracy
- Clarity and simplicity
- Constraint following (word limit, rules)
- Format correctness
- Consistency across platforms

## Algorithm
1. Start the experiment.
2. Select the input article on Cloud Computing.
3. Choose three AI platforms: ChatGPT, Gemini, and Claude.
4. Write a **Basic Prompt** with only the task.
5. Add a **Role** to create the Role Prompt.
6. Add the audience and purpose to create the Context Prompt.
7. Add rules and limits to create the Constraint Prompt.
8. Add a fixed layout to create the Output Format Prompt (final prompt).
9. Run all five prompts on every platform with the same article.
10. Compare the outputs on accuracy, simplicity, constraint following, and format.
11. Prepare the comparison tables and display the final result.

---

## INPUT ARTICLE

**Title: The Basics of Cloud Computing**

Cloud computing is the delivery of computing services such as servers, storage, databases, networking, and software over the internet. Instead of buying and maintaining physical hardware, users rent resources from a cloud provider and pay only for what they use.

Cloud services are offered in three main models: Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS). IaaS provides virtual machines and storage, PaaS gives developers an environment to build and deploy applications, and SaaS delivers ready-to-use software through a web browser.

Clouds can be deployed in three ways. A public cloud is shared among many customers, a private cloud is used by a single organization, and a hybrid cloud combines both.

The key benefits of cloud computing include scalability, cost efficiency, flexibility, and remote access. Resources can be increased or decreased based on demand. However, cloud computing also raises concerns about data security, dependence on internet connectivity, and vendor lock-in.

Cloud computing is widely used in online storage, video streaming, web hosting, big data analytics, and software development. Thus, it has become a core technology that helps individuals and organizations use computing power quickly and affordably.

---

## PROMPTS USED

### 1. Basic Prompt
```
Summarize the following article.

Article:
[Paste the article here]
```
*Only the task is given. Audience, length, and style are left to the AI.*

### 2. Role Prompt
```
You are an experienced computer science lecturer.
Summarize the following article.

Article:
[Paste the article here]
```
*A persona is added to influence tone and vocabulary.*

### 3. Context Prompt
```
You are an experienced computer science lecturer. The summary is for
first-year undergraduate students who are revising before an exam and
have no cloud computing background.
Summarize the following article.

Article:
[Paste the article here]
```
*Audience and purpose are added to improve relevance.*

### 4. Constraint Prompt
```
You are an experienced computer science lecturer. The summary is for
first-year undergraduate students revising before an exam.

Summarize the article following these rules:
- Maximum 60 words
- Use simple English
- No bullet points
- No opinions or outside information
- Use only facts from the article

Article:
[Paste the article here]
```
*Hard limits are added to control length and content.*

### 5. Output Format Prompt (Final Prompt)
```
You are an experienced computer science lecturer.

Context: The summary is for first-year undergraduate students revising
before an exam with no cloud computing background.

Task: Summarize the article below.

Constraints:
- Total length under 100 words
- Simple English
- Facts from the article only

Output format:
Title: (one line)
Summary: (2 sentences)
Key Points:
- Point 1
- Point 2
- Point 3
Limitation: (one line)
Takeaway: (one sentence)

Article:
[Paste the article here]
```
*A fixed layout is added so the output is predictable and reusable.*

---

## OUTPUT

### CHATGPT

**1. Basic Prompt**
Cloud computing delivers servers, storage, databases, and software over the internet, and users pay only for what they use instead of owning hardware. It has three service models (IaaS, PaaS, SaaS) and three deployment types (public, private, hybrid). Its benefits include scalability, cost savings, and flexibility, while concerns include security, internet dependence, and vendor lock-in. It is used in storage, streaming, hosting, analytics, and development.

**2. Role Prompt**
Think of cloud computing like renting electricity instead of owning a power plant. Companies rent servers, storage, and software from providers over the internet and pay for what they use. The service comes as IaaS, PaaS, or SaaS, and the cloud can be public, private, or hybrid. It scales easily and saves cost, but security and vendor lock-in need attention.

**3. Context Prompt**
Cloud computing means using computing resources like storage and software over the internet instead of owning hardware. For your exam, remember three service models (IaaS, PaaS, SaaS) and three deployment types (public, private, hybrid). Main benefits are scalability, cost efficiency, flexibility, and remote access. Main concerns are security, internet dependency, and vendor lock-in.

**4. Constraint Prompt**
Cloud computing provides servers, storage, and software over the internet, and users pay only for what they use. It offers IaaS, PaaS, and SaaS services through public, private, or hybrid clouds. It is scalable and cost-effective, but raises security, internet dependency, and vendor lock-in concerns.

**5. Output Format Prompt**
**Title:** Cloud Computing Basics
**Summary:** Cloud computing delivers computing services over the internet on a pay-per-use basis. It removes the need to buy and maintain physical hardware.
**Key Points:**
- Service models: IaaS, PaaS, SaaS
- Deployment types: public, private, hybrid
- Benefits: scalability, cost efficiency, flexibility
**Limitation:** Security, internet dependency, and vendor lock-in are concerns.
**Takeaway:** Cloud computing gives fast and affordable access to computing power.

---

### GOOGLE GEMINI

**1. Basic Prompt**
The article explains that cloud computing provides computing services such as storage, servers, and software through the internet, so users do not need their own hardware. It describes IaaS, PaaS, and SaaS models and public, private, and hybrid deployments. It lists scalability and cost efficiency as benefits and notes risks like security and vendor lock-in.

**2. Role Prompt**
Imagine borrowing books from a library instead of buying every book. Cloud computing works similarly: you use computing resources from a provider over the internet and pay only for your usage. Services are divided into IaaS, PaaS, and SaaS. It is flexible and affordable, although data security and vendor lock-in should be considered.

**3. Context Prompt**
Cloud computing lets you use storage, servers, and software over the internet without owning hardware. Key exam topics: the three service models (IaaS, PaaS, SaaS), the three deployment types (public, private, hybrid), the benefits (scalability, cost efficiency, flexibility, remote access), and the concerns (security, internet dependency, vendor lock-in).

**4. Constraint Prompt**
Cloud computing gives users servers, storage, and software through the internet on a pay-as-you-use basis. Its models are IaaS, PaaS, and SaaS, and it can be public, private, or hybrid. It is flexible and affordable but has security and vendor lock-in concerns.

**5. Output Format Prompt**
**Title:** Understanding Cloud Computing
**Summary:** Cloud computing provides servers, storage, and software over the internet. Users rent resources and pay only for what they use.
**Key Points:**
- Three models: IaaS, PaaS, SaaS
- Three types: public, private, hybrid
- Scalable, flexible, and cost-efficient
**Limitation:** Data security and vendor lock-in.
**Takeaway:** Cloud computing makes technology resources easier to access.

---

### CLAUDE

**1. Basic Prompt**
Cloud computing delivers computing services, including servers, storage, databases, and software, over the internet. Users rent resources and pay for what they use. The three service models are IaaS, PaaS, and SaaS, and the three deployment models are public, private, and hybrid. Benefits include scalability, cost efficiency, flexibility, and remote access; drawbacks include security concerns, internet dependence, and vendor lock-in.

**2. Role Prompt**
Cloud computing lets you use someone else's computers over the internet instead of buying your own. You rent what you need and pay only for what you use. Providers offer this as infrastructure (IaaS), development platforms (PaaS), or ready-made software (SaaS). It is flexible and affordable, but you must consider security and vendor lock-in.

**3. Context Prompt**
Cloud computing means accessing computing resources over the internet instead of owning hardware. For revision, focus on the three service models (IaaS, PaaS, SaaS), the three deployment types (public, private, hybrid), the four main benefits (scalability, cost efficiency, flexibility, remote access), and the three concerns (security, internet dependency, vendor lock-in).

**4. Constraint Prompt**
Cloud computing delivers servers, storage, and software over the internet, and users pay only for what they use. It comes as IaaS, PaaS, or SaaS and can be public, private, or hybrid. It is scalable and cost-efficient, but security, internet dependency, and vendor lock-in are concerns.

**5. Output Format Prompt**
**Title:** Basics of Cloud Computing
**Summary:** Cloud computing provides computing services over the internet so users can avoid buying hardware. They rent what they need and pay only for what they use.
**Key Points:**
- Service models: IaaS, PaaS, SaaS
- Deployment types: public, private, hybrid
- Benefits: scalability, cost efficiency, flexibility, remote access
**Limitation:** Security, internet dependency, and vendor lock-in are concerns.
**Takeaway:** Cloud computing offers fast, affordable access to computing resources.

---

## COMPARISON TABLE

### A. Prompt Type Comparison

| Prompt Type | Added Element | Control Level | Consistency | Best For |
|---|---|---|---|---|
| Basic | None | Very Low | Low | Quick, casual use |
| Role | Persona | Low | Low to Medium | Tone and style |
| Context | Audience and purpose | Medium | Medium | Relevance to the reader |
| Constraint | Rules and limits | High | High | Accuracy and length control |
| Output Format | Fixed structure | Very High | Very High | Apps and automation |

### B. Platform Evaluation (rating out of 5)

| Platform | Prompt Type | Accuracy | Simplicity | Followed Constraints | Format Correct | Overall |
|---|---|---|---|---|---|---|
| ChatGPT | Basic | 5 | 4 | N/A | N/A | 3 |
| ChatGPT | Role | 4 | 5 | N/A | N/A | 4 |
| ChatGPT | Context | 5 | 5 | N/A | N/A | 4 |
| ChatGPT | Constraint | 5 | 5 | 5 | N/A | 5 |
| ChatGPT | Output Format | 5 | 5 | 5 | 5 | 5 |
| Gemini | Basic | 4 | 4 | N/A | N/A | 3 |
| Gemini | Role | 4 | 5 | N/A | N/A | 4 |
| Gemini | Context | 5 | 4 | N/A | N/A | 4 |
| Gemini | Constraint | 5 | 5 | 5 | N/A | 5 |
| Gemini | Output Format | 5 | 5 | 5 | 5 | 5 |
| Claude | Basic | 5 | 4 | N/A | N/A | 4 |
| Claude | Role | 4 | 5 | N/A | N/A | 4 |
| Claude | Context | 5 | 5 | N/A | N/A | 4 |
| Claude | Constraint | 5 | 5 | 5 | N/A | 5 |
| Claude | Output Format | 5 | 5 | 5 | 5 | 5 |

### C. Platform Findings

| Platform | Strength | Limitation |
|---|---|---|
| ChatGPT | Clear, student-friendly wording with good analogies | Analogies in the Role prompt add content that is not in the article |
| Gemini | Good structure and easy-to-follow explanations | Basic and Role outputs were slightly less detailed |
| Claude | Stayed closest to the article and covered every key point | Plain tone with fewer analogies in the Role prompt |

---

## OBSERVATIONS
- The **Basic prompt** gave correct but uncontrolled output; the length and style varied on every platform.
- The **Role prompt** changed the tone (analogies, teaching style) but not the length or structure.
- The **Context prompt** made the output revision-oriented and more relevant to students.
- The **Constraint prompt** gave the shortest and most factual summaries, and all platforms stayed within the word limit.
- The **Output Format prompt** gave an identical layout on all three platforms, so the output can be reused directly in an app or report.
- Role prompts on ChatGPT and Gemini added analogies (electricity, library) that are not in the article, which shows a small risk of added content when facts are not restricted.

## RESULT
The experiment compared five prompt structures (Basic, Role, Context, Constraint, and Output Format) on three AI platforms (ChatGPT, Gemini, and Claude) for text summarization of an article on Cloud Computing.

All three platforms performed well, and the quality improved step by step as more structure was added. The **Output Format Prompt** was selected as the best technique because it combined role, context, constraints, and a fixed layout to give consistent, accurate, and ready-to-use summaries. Hence, layering prompt elements increases reliability, and the final prompt works well across different AI platforms.
