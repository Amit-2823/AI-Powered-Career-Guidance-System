# Final Report: Section 8 (Generative AI Module)

> **Status:** Reviewed and confirmed by the team. Author: Amit Mondal (Generative
> AI Integration).

---

## 8. Generative AI Module

### 8.1 Overview

The system integrates a Large Language Model through OpenRouter, a unified API that gives access to multiple AI models through a single endpoint. Since OpenRouter follows the OpenAI API format, integration required minimal custom code: the standard OpenAI Python client can be pointed at OpenRouter's base URL and used as usual.

Within the application, this integration powers two features: the AI Career Guidance explanation generated for every submitted profile, and the AI Career Assistant, an interactive chat added later in the project so students can ask follow-up questions about their results.

### 8.2 API Configuration and Client Setup

The OpenAI-compatible client is initialized once, with the OpenRouter base URL (`https://openrouter.ai/api/v1`) and an API key. The key is read from a configuration module rather than hardcoded into the application, so it can be rotated or updated without touching the main source code and so it never needs to be committed to version control (relevant since the project's repository is public). This client is created a single time and reused for every AI request in the session, rather than being recreated on each call.

![Figure 1: OpenRouter client initialization](images/amit_ai_module_fig1.png)

*Figure 1. Initialization of the OpenRouter client using the OpenAI-compatible Python SDK.*

![Figure 2: API key configuration](images/amit_ai_module_fig2.png)

*Figure 2. Loading the OpenRouter API key from the configuration file (`config.py`).*

### 8.3 Request Workflow

The request workflow follows a consistent sequence for every AI-generated response:

1. The user submits their profile (academic background, technical and soft skills, interests, and preferred industry).
2. The machine learning model generates the top three career recommendations for that profile.
3. The application builds a prompt combining a system message (defining the AI's role as a career guidance assistant) and a user message (the student's profile together with the ML recommendations).
4. This prompt is sent to OpenRouter using the standard `chat.completions.create()` method.
5. OpenRouter forwards the request to the configured model, which generates a response.
6. The application validates the response before displaying it.

![Figure 3: AI model selection](images/amit_ai_module_fig3.png)

*Figure 3. Model selection through OpenRouter in the original implementation. Note: the exact model slug shown here has since changed; see the Editorial Note at the end of this section.*

![Figure 4: System prompt](images/amit_ai_module_fig4.png)

*Figure 4. System prompt defining the AI's role and behavior.*

![Figure 5: User prompt](images/amit_ai_module_fig5.png)

*Figure 5. User prompt containing the dynamically generated student profile.*

![Figure 6: API request](images/amit_ai_module_fig6.png)

*Figure 6. Sending a chat completion request to the OpenRouter API.*

### 8.4 Response Validation and Error Handling

Before displaying a result to the user, the application checks that a response was actually returned, that it contains at least one generated choice, and that the generated message contains usable text. This check exists because an API can occasionally return a technically valid but empty or malformed response, and displaying that directly would be a confusing user experience.

![Figure 7: Response validation](images/amit_ai_module_fig7.png)

*Figure 7. Validation of the API response before displaying the generated content.*

All API calls are wrapped in exception handling, so that network issues, invalid credentials, rate limits, or unexpected provider-side errors are caught rather than crashing the application. When an error occurs, the user sees a clear, non-technical notice that the AI explanation is temporarily unavailable, while the rest of the application (particularly the ML-based recommendations) continues to work normally. This separation between the ML pipeline and the AI explanation layer proved valuable during testing: on two occasions the configured AI model became unavailable (Section 10.3), and in both cases users continued to receive complete recommendations regardless.

![Figure 8: Error handling](images/amit_ai_module_fig8.png)

*Figure 8. Exception handling mechanism for API communication failures.*

### 8.5 Resilience: Primary and Fallback Models

To reduce the chance of the AI explanation being unavailable, the integration is configured with a primary and a fallback model rather than a single model. If the primary model is unavailable, busy, or returns an invalid response, the application automatically retries with the fallback before showing an error to the user. During testing, this design was validated directly: it was exercised both when a model was rate-limited and when a model was discontinued by the provider (Section 10.3), and in both cases the fallback mechanism worked as intended.

![Figure 9: AI Assistant module](images/amit_ai_module_fig9.png)

*Figure 9. AI Assistant module (`ask_ai`) for answering career-related follow-up questions using the OpenRouter API.*

### 8.6 Advantages of This Approach

Using OpenRouter rather than integrating a single provider's API directly gave the project several practical benefits: one interface for accessing many models, compatibility with the widely-used OpenAI SDK (minimizing custom integration code), the ability to change the underlying model without restructuring the application, and a foundation that scales to future extensions such as additional AI-powered features.

### 8.7 Extensions Built on This Foundation

The same client and request pattern established here were reused, without modification, for two features added later in the project: the AI Career Assistant (a conversational interface that keeps the student's profile and recommendations in context across a multi-turn chat) and Resume Analysis (which sends extracted resume text to the same model for evaluation against the student's top recommended career). Both are described in their respective sections of this report.

---

> **Note:** The original write-up for this section referenced a specific model, `mistralai/mistral-small-3.2-24b-instruct:free`, as the model in use. During later testing, the live configuration was found to use different models: the current deployment uses `nvidia/nemotron-3-ultra-550b-a55b:free` as the primary model and `cohere/north-mini-code:free` as the fallback (see DEF-03 in the testing plan). This section has been written to describe the integration architecture accurately without naming a specific model in the body text, since the exact model in use has changed more than once during the project (OpenRouter's free-tier model availability changes frequently, as documented in DEF-03) and may change again before submission. The current model names should be verified directly against `frontend/gemini.py` immediately before submission, and stated explicitly in the final version of this section.
