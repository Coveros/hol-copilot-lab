# Exercise 2 - Exploring the Codebase with GitHub Copilot

#### Duration: 30 minutes

## 🎯 Learning Objectives

By the end of this exercise, you will:
- Use GitHub Copilot Chat in "Ask" mode to understand unfamiliar codebases
- Distinguish agent selection, agent modes, and tool permissions in Copilot Chat
- Learn how to efficiently navigate and analyze project structure with AI assistance
- Understand how to identify build processes, testing frameworks, and dependencies
- Develop strategies for onboarding to new projects using GitHub Copilot

## 🍎 Scenario: Your First Day at The Daily Harvest

Welcome to your first day as a developer at The Daily Harvest! Your manager has just given you access to the e-commerce repository, but like any new team member, you need to understand:
- What does this application actually do?
- How is the code organized and structured?
- What technologies and frameworks are being used?
- How do I build, run, and test the application?

As a modern developer, you'll leverage GitHub Copilot Chat to accelerate your onboarding process and get productive quickly.

## 🤖 Introduction to GitHub Copilot Chat

GitHub Copilot Chat is an AI-powered conversational interface that helps you understand code, generate implementations, and solve development challenges. In a **Copilot** session, the chat controls separate three choices: the agent you interact with, how the agent works, and when its tool calls need approval.

> **Note:** Controls and available options can vary with your VS Code version, session target, and organization settings. The descriptions below follow the **Copilot** session experience; other session targets may organize these options differently.

### 1. Choose an agent

Use the agent selector below the chat input to choose between:

| Agent | Purpose | Best for |
|-------|---------|----------|
| **Ask** | Answers questions and explores the codebase using read-only tools, without changing project files. | Understanding existing code and learning new concepts. |
| **Agent** | Works on tasks using tools and can implement and validate changes. | Fixes, features, tests, and multi-file changes. |

The selector can also offer **Configure Custom Agents** for specialized workflows. This lab focuses on the built-in options.

### 2. Choose how the agent works

When using **Agent** in a Copilot session, open the **Agent mode** control to choose a workflow:

| Agent mode | Purpose | Best for |
|------------|---------|----------|
| **Interactive** | Collaborate with the agent step by step, guiding it through the task. | Changes where you want to provide frequent feedback. |
| **Plan** | Research the task and prepare a plan for review before implementation. | Clarifying requirements, identifying affected files, and planning tests. |
| **Autopilot** | Let the agent continue working across turns until it determines the task is complete, within the selected permissions. | Well-defined tasks where you want more autonomous execution. |

Review and refine a plan before choosing whether to implement it. You can also start the dedicated planning workflow with `/plan`. Planning and approving tool actions are separate decisions. See [Plan work with agents](https://code.visualstudio.com/docs/agents/run/planning).

### 3. Choose tool permissions

Open the **Permissions** control to decide when Copilot should ask you to review tool calls:

| Permission level | How approvals work |
|------------------|--------------------|
| **Manual permissions** | Requests review for actions not already approved by the runtime, a rule, or a saved approval. Not every action necessarily prompts. |
| **Assisted permissions** | Uses a model to assess proposed actions and request review when needed. This assessment can make mistakes. |
| **Allow all** | Skips ordinary tool confirmations, including for potentially destructive actions. Use only in a trusted environment and understand the risks. |

**Sandboxing for terminal**, when available, separately restricts which files and network destinations terminal commands can access. Permissions determine when an action needs approval; sandboxing limits access even when an action is approved. Autopilot does not itself grant permissions or bypass sandbox restrictions. Review commands and their targets before approving them, and follow your organization's policies. For this lab, keep **Manual permissions** unless your instructor or organization directs otherwise. See [Manage approvals and permissions](https://code.visualstudio.com/docs/agents/run/approvals).

For exploring an unfamiliar codebase, **Ask mode** is ideal because it allows you to:
- Query specific files or code patterns without making changes
- Get high-level explanations of project structure and purpose
- Understand dependencies, build processes, and testing strategies
- Ask follow-up questions to deepen your understanding

## 🧠 Choosing the Right AI Model

GitHub Copilot Chat offers access to multiple AI models, each with different strengths and capabilities. Understanding when to use each model can significantly improve your development experience.

### Available Models

GitHub Copilot provides access to several AI models from leading providers such as OpenAI, Anthropic, Google, and others. The available options are constantly evolving. For the most up-to-date information about supported models and their capabilities, see the official documentation: [GitHub Copilot Supported Models](https://docs.github.com/copilot/reference/ai-models/supported-models)

Different models excel at different types of tasks. For detailed information about each model's strengths and ideal use cases, see the [AI Models Comparison Guide](https://docs.github.com/copilot/reference/ai-models/model-comparison):
- Some are optimized for **code understanding and analysis**
- Others excel at **complex reasoning and problem-solving**
- Some prioritize **speed for quick responses**
- Others focus on **detailed explanations and accuracy**

### Copilot Fusion and automatic model selection

Instead of choosing an individual model, you can select **Copilot Fusion** from the model selector when it is available. Fusion is a model routing and orchestration system, not a single AI model. It chooses models and an execution pattern for the task and presents one final response. Depending on the task and effort level, it may use one model or coordinate multiple models—for example, to draft, review, and revise a solution.

The effort level shown next to Fusion controls the trade-off between capability, speed, and cost:

| Effort level | Typical use |
|--------------|-------------|
| **Standard** | Everyday tasks; selects one model for each task. |
| **High** | Substantial, well-scoped coding tasks where additional review may be worth the time and AI credits. |
| **Max** | Tasks that benefit from deeper reasoning and more thorough analysis. |

Fusion is separate from the agent, agent mode, and permissions you select. Higher effort or multiple model calls can take longer and consume more AI credits; always review the result. Available options depend on your account, settings, and organization policies. If Fusion is unavailable, you may see **Auto**, which selects a model for each request rather than orchestrating multiple models.

To try it in this lab, select **Copilot Fusion** and **Standard** in the model picker, if available, then ask one of the project overview questions below. Compare its answer with an individual model if you wish.

Learn more: [About Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion), [Use Copilot Fusion in VS Code](https://code.visualstudio.com/docs/agent-customization/language-models#_use-copilot-fusion), and [Auto Model Selection](https://docs.github.com/copilot/concepts/auto-model-selection).

### 🪙 Saving Tokens with Modes and Models

Using GitHub Copilot efficiently is not only about choosing a powerful model. It is also about selecting the right mode and providing only the context needed for the task. Good context management can reduce repetition, improve response quality, and help you get more work done with fewer requests.

Use the modes according to the size and purpose of the task:

- **Ask**: Use for focused questions, explanations, troubleshooting, and codebase exploration. Start here when you need information without making changes.
- **Agent + Plan**: Use before a complex task to clarify requirements, identify affected files, and define implementation steps. A good plan can prevent repeated prompts and unnecessary revisions.
- **Agent + Interactive**: Use when the task requires coordinated changes, tool usage, or work across multiple files. Avoid using it for questions that Ask can answer directly.
- **Agent + Autopilot**: Consider for well-defined tasks when you want the agent to keep working independently, while still respecting the selected permissions.

Follow these practices to use tokens efficiently:

- Provide the smallest relevant context instead of including unrelated files or the entire workspace.
- Write clear prompts with the goal, constraints, and expected result in one request.
- Ask focused follow-up questions instead of repeating the full original prompt.
- Use a faster model for simple explanations and routine tasks; choose a model with stronger reasoning when the task involves architecture, debugging, or multiple dependencies.
- Use Plan to break large requests into clear steps, review the plan, and then choose whether to implement it.
- Review Copilot's response before sending another request so you can refine the next prompt with specific feedback.


### 🔄 Experimenting with Different Models

Try asking the same question to different models to compare their responses! Each model may provide unique insights or different perspectives on the same problem.

**How to Switch Models:**
1. In GitHub Copilot Chat, look for the model selector (usually below the text area in which prompts can be submitted)
2. Click on the current model name to see available options
3. Select a different model and ask your question


## 🔍 Step 1: Understanding the Project Purpose

Let's start by getting a high-level understanding of what this application does.

### Instructions:
1. In GitHub Copilot Chat, choose the **Copilot** session target if necessary, then select **Ask** from the agent selector.
2. Ask GitHub Copilot some questions to help you understand the application as it is currently working. 
3. **Try different models**: Start with the default model, then experiment with others to see how their explanations differ

If you get stuck, try using these sample prompts to explore the project:

<details>
  <summary>Sample Prompts</summary>
  
  ```
  What is the main purpose of this application? What does it do?
  ```

  ```
  Looking solely at the application itself, can you give me an overview of the project's features and functionalities?
  ```

  ```
  What type of application is this? Is it a web app, API, desktop app, or something else?
  ```

</details>

### 💡 What to Expect from GitHub Copilot

When you ask these questions, GitHub Copilot will analyze your workspace and provide insights such as:
- **Application Type**: Whether it's an e-commerce site, API, web application, etc.
- **Core Features**: Key functionality like user authentication, product catalogs, payment processing
- **Technology Stack**: Programming languages, frameworks, and architectural patterns in use
- **Business Domain**: The industry or use case the application serves

GitHub Copilot's responses will be based on analyzing your codebase structure, configuration files, dependencies, and code patterns. The more specific your questions, the more targeted and useful the responses will be.

## 🏗️ Step 2: Analyzing Project Structure

Now let's understand how the code is organized and what the folder structure tells us.

### Instructions:
Ask GitHub Copilot some questions to help you understand the organization of the codebase. **Experiment**: Try asking the same structural question to different models - you might get varying levels of detail or different organizational perspectives! If you get stuck, try using these sample prompts to explore the project:

<details>
  <summary>Sample Prompts</summary>

  ```
  How is this project structured? Can you explain the main folders and their purposes?
  ```

  ```
  What are the most important files I should understand as a new developer on this project?
  ```

  ```
  Are there any configuration files I should be aware of? What do they control?
  ```

</details>

### 💡 What to Expect from GitHub Copilot

When you ask these questions, GitHub Copilot will analyze the files and folders in your workspace and provide a structural breakdown, including:
- **Folder Roles**: Explanations of what code lives in main directories like `src/`, `tests/`, `public/`, or `components/`.
- **Key Files**: Identification of critical files such as `eCommApp/package.json`, `eCommApp/README.md`, or main entry points (e.g., `index.js`, `main.py`).
- **Architectural Patterns**: Insights into how the project is organized (e.g., MVC, layered architecture, microservices).
- **Configuration Details**: Information about configuration files like environment variables (`.env`), build configuration (e.g., `webpack.config.js`), or database connection settings.

GitHub Copilot's response helps new developers quickly orient themselves by providing a map of the codebase organization.

## 💻 Step 3: Identifying Technologies and Frameworks

Understanding the tech stack is crucial for knowing what skills you'll need and how to work effectively.

### Instructions:
Ask GitHub Copilot some questions to help you understand the technologies and frameworks used within the codebase. 

If you get stuck, try using these sample prompts to explore the project

<details>
  <summary>Sample Prompts</summary>

  ```
  What programming languages are used in this project?
  ```

  ```
  What frameworks and libraries does this project depend on? Can you explain what each major one does?
  ```

  ```
  What's the package.json/requirements.txt/build.gradle telling me about the dependencies?
  ```

</details>

If GitHub Copilot mentions any technologies you're unfamiliar with, don't hesitate to ask follow-up questions! Remember, GitHub Copilot Chat isn't just for understanding your specific codebase—it's your **onboarding buddy**, **technical sounding board**, and **intelligent search engine** all rolled into one.

<details>
  <summary>Sample Follow-up Prompts</summary>

  ```
  Can you explain what [framework name] is and why it might be used in this type of project?
  ``` 

  ```
  What are the key benefits of using [library name] over other similar libraries?
  ``` 

  ```
  How does [technology name] work at a high level?
  ```
</details>

### 🎁 Optional Model Experimentation Challenge

Technical framework questions are great for comparing models - try asking about a complex technology stack with different available models to see different explanation styles! 

**Try This**: Pick one technology or framework from the project and ask about it using different available models. Try each of these three prompts and compare the responses.

1. "What is [technology] and how does it work?"
2. "Explain [technology] and its role in this project"
3. "Analyze the architectural benefits of using [technology] in this context"

**Questions to Consider:**
- Which model gave the most comprehensive explanation?
- Did any model provide unique insights the others missed?
- Which explanation style did you prefer and why?
- How did the depth of technical detail vary between models?


## 🔨 Step 4: Understanding the Build Process

Now let's figure out how to actually build and run this application.

### Instructions:

Ask GitHub Copilot how to build your codebase. If you get stuck you can use the below sample prompts:

<details>
  <summary>Sample Prompts</summary>

  ```
  How do I build this project? What are the build commands?
  ```

  ```
  What do I need to install or set up before I can run this project locally?
  ```

  ```
  Are there any environment variables or configuration I need to set up?
  ```

  ```
  How do I start the development server or run the application?
  ```

</details>

### ⚙️ Try It Yourself:
1. Follow the build instructions GitHub Copilot provided
2. Try to start the development server
3. If you encounter errors, ask GitHub Copilot for help troubleshooting

<details>
  <summary>Hints</summary>

  You can build the project by [opening a terminal](https://code.visualstudio.com/docs/terminal/getting-started) in Visual Studio Code and running the following commands:

  ```
  cd eCommApp
  npm install
  npm run dev
  ```
</details>

Once you have the application running locally, you can explore its functionality in your web browser at `http://localhost:3000`. See how the website compares to the high-level description GitHub Copilot provided earlier! You can test basic features like browsing products, adding items to the cart, and checking out.

## 🧪 Step 5: Understanding the Testing Strategy

Testing is crucial for maintaining code quality. Let's explore what testing frameworks and practices are in place.

### Instructions:

Ask GitHub Copilot how the codebase is being tested. If you get stuck you can use the below sample prompts:

<details>
  <summary>Sample Prompts</summary>

  ```
  How do I run the tests for this project? What testing frameworks are being used?
  ```

  ```
  What types of tests exist in this codebase? (unit, integration, e2e, etc.)
  ```

  ```
  Can you analyze the test coverage? Are there areas that might need more testing?
  ```

  ```
  How are tests organized? Where should I put new tests?
  ```

</details>

### 📈 Extension: Test Coverage Deep Dive
**Advanced Prompts:**

```
Can you identify which files or functions have low or missing test coverage?
```

```
What would be good candidates for adding more tests to improve coverage?
```

## 🎁 Optional Task: Building a Better `eCommApp/README.md`

Now that you understand the project structure and setup process, let's use GitHub Copilot to improve `eCommApp/README.md` for future developers. This activity targets the README inside the application directory, not the repository root README.

### Instructions:
1. Use GitHub Copilot to analyze `eCommApp/README.md` and suggest improvements. See the below sample prompts if you get stuck.
2. Create or enhance `eCommApp/README.md` based on your exploration.

<details>
  <summary>Sample Prompts</summary>

  ```
  Analyze eCommApp/README.md. What is missing that would help new developers set up and work on the application?
  ```

  ```
  Based on our conversation about this project, help me improve eCommApp/README.md with a comprehensive "Quick Start Guide". Include setup steps, key commands, tests, and important files to know about.
  ```

  ```
  Can you suggest a better project description and feature list for eCommApp/README.md based on the actual codebase?
  ```

</details>

### 💡 Pro Tips for README Enhancement:
- Include actual setup commands you've tested
- Add troubleshooting sections for common issues
- Document environment requirements and dependencies
- Include links to important files and folders
- Add examples of common development tasks

### 🔄 Iterative Improvement:
After GitHub Copilot generates documentation, you can refine it:

```
Can you make this setup guide more beginner-friendly?
```

```
Add a troubleshooting section for common setup issues.
```

```
Include examples of how to run different types of tests.
```

## 💡 Tips and Tricks

### 🤝 GitHub Copilot as Your Learning Partner

Think of GitHub Copilot Chat as having a knowledgeable senior developer sitting next to you who's always available to answer questions. You can ask about:

**Technology Fundamentals:**

```
What is React and why is it popular for web development?
```

```
Explain the difference between REST APIs and GraphQL.
```

```
What are the pros and cons of using TypeScript vs JavaScript?
```

**Best Practices & Patterns:**

```
What's the MVC pattern and how does it apply to web development?
```

```
When should I use async/await vs Promises in JavaScript?
```

```
What are some common security considerations for web applications?
```

**Troubleshooting & Problem Solving:**

```
I'm getting this error: [paste error message]. What does it mean and how can I fix it?
```

```
What's the difference between 500 and 404 HTTP status codes?
```

```
Why might my tests be failing intermittently?
```

### 💡 Pro Tips for Effective Learning with GitHub Copilot

1. **Ask "Why" Questions**: Don't just ask what something does—ask why it's used

    ```
    Why would a team choose Redux over React's built-in state management?
    ```

2. **Request Comparisons**: Understanding alternatives helps you make better decisions

    ```
    Compare Docker vs virtual machines - when would I use each?
    ```

3. **Get Context**: Ask how technologies fit into the bigger picture

    ```
    How does JWT authentication work in a typical web application flow?
    ```

4. **Seek Examples**: Request practical demonstrations

    ```
    Can you show me a simple example of how middleware works in Express.js?
    ```

### 🔍 Making the Most of Your AI Learning Buddy

**Start Broad, Then Go Deep:**
- Begin with general concepts: "What is containerization?"
- Then get specific: "How do I write a good Dockerfile for a Node.js app?"

**Don't Be Afraid to Ask "Dumb" Questions:**
- "What's the difference between a library and a framework?"
- "Why do developers use version control?"
- "What does 'full-stack' actually mean?"

**Use It as a Sanity Check:**
- "Does this approach make sense for solving [problem]?"
- "Am I overthinking this, or is there a simpler way?"
- "What are the potential downsides of this solution?"

Remember: Every expert was once a beginner. GitHub Copilot Chat gives you a judgment-free space to ask questions, explore concepts, and build your understanding at your own pace!


## 🏆 Exercise Wrap-up

Congratulations! You've successfully used GitHub Copilot Chat in Ask mode to:
- ✅ Understand the purpose and functionality of an unfamiliar codebase
- ✅ Analyze project structure and organization
- ✅ Identify technologies, frameworks, and dependencies
- ✅ Learn how to build, run, and test the application

### Reflection Questions:
1. How did using GitHub Copilot Chat change your approach to exploring a new codebase compared to manual exploration?
2. What types of questions were most effective for getting useful information?
3. Were there any areas where GitHub Copilot's explanations needed clarification or weren't accurate?
4. **Model Comparison**: Which AI models did you try, and what differences did you notice in their responses?
5. **Model Preferences**: Did you develop preferences for certain models for specific types of questions? Why?
6. When would you choose **Ask**, **Agent + Plan**, or **Agent + Autopilot**? How do permissions affect what the agent can do without asking?

### Key Takeaways:
- GitHub Copilot Chat can dramatically accelerate codebase onboarding
- Starting with high-level questions and drilling down works well
- Always verify critical build/setup instructions by actually trying them
- Use follow-up questions to deepen understanding of unfamiliar technologies
- **Different AI models excel at different tasks** - experimenting with multiple models gives you a more complete picture
- **Model selection strategy** can improve both the quality and speed of your development workflow

## 🚀 Next Steps

In the next exercise, we'll use what we've learned about the codebase to start improving test coverage and implementing new features for The Daily Harvest's e-commerce platform!

#### You have successfully completed the lab.

<table align="center">
  <tr>
    <td><a href="Lab-1-Getting-Started.md"><strong>&larr; Previous Lab</strong></a></td>
    <td>&nbsp;&nbsp;&nbsp;</td>
    <td><a href="Lab-3-Code-Editing.md"><strong>Next Lab &rarr;</strong></a></td>
  </tr>
</table>