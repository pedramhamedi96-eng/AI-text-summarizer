
# AI Text Summarizer

## 1. AI Feature Selection

**Feature Name:** AI Text Summarizer

**Description:**
An AI-powered feature that summarizes long texts into short, clear, and meaningful summaries.

**Purpose:**
- Summarize long articles.
- Extract important information.
- Save reading time.
- Help students understand long texts.

## 2. Prompt Input and Output

### Input

The user enters a long text that needs to be summarized.

### AI Prompt

You are an AI text summarizer.

Summarize the following text in simple language.
Keep the main ideas and important information.
Do not add information that is not in the original text.

Text: {user_input}

### Expected Output

A short and clear summary containing the main ideas of the original text.

## 3. Output Validation

The AI output will be checked using these criteria:

1. Empty Check: The output must not be empty.
2. Length Check: The summary should be shorter than the original text.
3. Language Check: The output language should match the requested language.
4. Relevance Check: The summary must be related to the original text.
5. Accuracy Check: The summary must not contain invented information.

## 4. Demo Presentation

The demo will include:

- A text input box for entering text.
- A Generate Summary button.
- An output section displaying the AI-generated summary.
- A validation status showing whether the output is valid.

## 5. Expected Result

The user enters a long text, clicks the Generate Summary button, and receives a short and meaningful summary.
