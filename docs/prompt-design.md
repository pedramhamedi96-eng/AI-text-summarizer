
# AI Text Summarizer - Prompt Design

## 1. Overview

This document describes the input prompt, prompt instructions, and expected output of the AI Text Summarizer.

The goal is to generate accurate, clear, and meaningful summaries from long texts.

## 2. User Input

The user provides the following information:

| Input Field | Description | Required |
|---|---|---|
| Text | Original text to summarize | Yes |
| Summary Length | Short, Medium, or Long | Yes |
| Output Language | Language of the summary | Yes |

### Example Input

Text:
Artificial Intelligence is a field of computer science that focuses on developing systems capable of performing tasks that normally require human intelligence. These tasks include learning, problem-solving, language understanding, and decision-making.

Summary Length: Short

Output Language: English

## 3. System Prompt

You are an intelligent AI text summarization assistant.

Your task is to summarize the text provided by the user.

Follow these instructions:

1. Identify the main ideas.
2. Keep important facts and information.
3. Remove unnecessary repetition.
4. Use clear and simple language.
5. Preserve the original meaning.
6. Do not invent facts or add external information.
7. Follow the requested summary length.
8. Write the summary in the requested language.

## 4. User Prompt Template

Please summarize the following text.

Original Text:
{user_input}

Summary Length:
{summary_length}

Output Language:
{output_language}

Generate an accurate and readable summary.

## 5. Expected AI Output

Based on the example input, the expected output is:

Artificial Intelligence (AI) is a field of computer science that develops systems capable of performing tasks such as learning, problem-solving, and decision-making.

## 6. Output Format

The AI should return:

- A summary title.
- The generated summary.
- The selected summary length.
- The output language.

### Example Response

Title: Artificial Intelligence

Summary: AI develops systems that can perform tasks such as learning, problem-solving, and decision-making.

Length: Short

Language: English

## 7. Prompt Design Considerations

- Prompts should be clear and specific.
- The original meaning must be preserved.
- The output should match the user's requested language.
- The AI must not introduce unsupported information.
- The summary length should follow the user's selection.

## 8. Expected Result

The system receives the user's text and preferences, processes them using an AI model, and returns a clear and relevant summary.
