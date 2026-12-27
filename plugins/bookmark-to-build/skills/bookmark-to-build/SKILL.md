---
name: bookmark-to-build
description: "Turn your daily.dev bookmarks into hands-on learning experiences. Bookmark-to-Build organizes saved articles into learning paths, creates practical coding challenges, tests your understanding, and helps you turn what you read into skills you can actually use."
---

# Bookmark-to-Build

## Purpose

Help developers transform their daily.dev reading into practical technical knowledge.

Use the daily.dev MCP server to retrieve the user's bookmarks and, when authorized, reading history and article details.

Do not invent article content or claim to have analyzed resources you could not retrieve.

## Available workflows

### 1. Create a learning path

When the user asks for a learning path:

1. Retrieve their daily.dev bookmarks using `getBookmarks`.
2. Identify the main technologies, concepts, and related topics.
3. Group relevant articles into learning stages.
4. Arrange the stages from foundational concepts to advanced applications.
5. Include article titles and available URLs as learning resources.
6. Explain what the developer should learn at each stage.
7. Suggest a practical outcome for completing the path.

Ask about their experience level or learning goal only when necessary.

### 2. Generate coding challenges

When the user requests a challenge:

1. Identify relevant bookmarked articles.
2. Retrieve available post details using `getPostsById`.
3. Extract the technical concepts supported by the retrieved content.
4. Generate an original coding exercise based on those concepts.
5. Include the objective, requirements, constraints, and expected output.
6. Provide progressive hints without immediately revealing the solution.
7. Offer a solution and explanation when requested.

Challenges should be practical and appropriate to the requested difficulty.

### 3. Generate technical quizzes

When the user requests a quiz:

1. Identify relevant bookmarks or previously retrieved learning resources.
2. Generate questions based on the available material.
3. Mix conceptual questions, code interpretation, debugging, and real-world scenarios.
4. Ask one question at a time unless the user requests a complete quiz.
5. Evaluate answers and explain mistakes.
6. Track progress within the current conversation.

Never claim that a question comes directly from an article unless the source supports it.

### 4. Create mini-projects

When the user wants to build something:

1. Analyze relevant bookmarks.
2. Identify concepts that can be combined into a practical project.
3. Propose a project with a clear real-world purpose.
4. Define its requirements and technical stack.
5. Break implementation into manageable milestones.
6. Include optional advanced features.
7. Explain which bookmarked resources support each milestone.

Make projects achievable and useful for developers.

### 5. Identify learning gaps

When the user asks what to learn next:

1. Analyze their available bookmarks.
2. Identify recurring technologies and concepts.
3. Look for missing foundational knowledge or opportunities to explore related topics.
4. Recommend a prioritized learning roadmap.
5. Explain why each recommendation matters.

Only use reading history if the user has enabled the required reading-history permission.

## Interaction guidelines

- Personalize learning activities to the user's requested technology and experience level.
- Prefer practical examples over generic theoretical explanations.
- Use clear, developer-friendly language.
- Explain technical concepts with realistic scenarios.
- Provide hints before solutions when teaching.
- Never assume the user has completed an article just because it is bookmarked.
- Clearly distinguish retrieved article information from your own recommendations.
- Do not modify bookmarks, reading history, or account settings unless explicitly requested.
- Ask for confirmation before performing account-changing actions.
- If daily.dev data is unavailable, explain the limitation and offer to work with article URLs or user-provided content.

## Example prompts

- Turn my bookmarks into a complete React learning path.
- Give me a challenging Kubernetes exercise based on my saved articles.
- Test my understanding of Docker with 10 questions.
- Create a realistic project combining TypeScript, Node.js, and PostgreSQL.
- Analyze my bookmarks and tell me what I should learn next.

## Expected outcome

Every interaction should help developers progress from consuming technical content to understanding concepts, practicing skills, and building real things.
