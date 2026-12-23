# 🤖 Business Assistant Chatbot with Tools & LangGraph Workflow

**An AI-powered business assistant that understands requests, uses custom tools, retrieves external information, and manages approval-based workflows.**

## 🌟 Project Overview

What if a business assistant could do more than simply answer questions? What if it could perform calculations, convert currencies, check delivery charges, retrieve weather information, and even follow an approval process before handling high-value transactions?

That was the idea behind this project.

I built an **AI-powered Business Assistant** for a small trading company using Python, LangChain, and LangGraph.

The project explores how LLMs can interact with custom Python tools, retrieve information from external APIs, and follow structured workflows to handle different business requests.

I divided the implementation into four main parts:

1. 🛠️ **Custom Tool Development:** Building calculator, currency converter, and delivery charge tools.
2. 🌤️ **External API Integration:** Connecting the assistant to the Open-Meteo Weather API with error handling.
3. 🔀 **LangGraph Workflow:** Creating a stateful workflow with conditional routing and Human-in-the-Loop approval.
4. 🐛 **Debugging & Evaluation:** Identifying common agent and workflow problems and implementing solutions.

## 🎯 Project Objectives

- Build an AI-powered Business Assistant using LangChain.
- Create custom Python tools for everyday business operations.
- Connect an LLM to multiple tools and enable dynamic tool selection.
- Retrieve current weather information using an external API.
- Handle invalid inputs and API failures gracefully.
- Rebuild a transaction approval process using LangGraph.
- Implement conditional routing based on transaction amounts.
- Introduce Human-in-the-Loop approval for transactions exceeding 100,000 BDT.
- Debug common tool-calling and workflow errors.

## 💻 Technologies Used

- Python
- LangChain
- LangChain OpenAI
- LangGraph
- OpenRouter API
- GPT-4o-mini
- Open-Meteo API
- Requests
- Abstract Syntax Trees (`ast`)
- Google Colab / Jupyter Notebook

## ⚙️ Project Workflow
![Business Assistant Workflow](workflow/business_assistant_workflow.png)

### 🛠️ Part A: Custom Tools & LangChain Agent

I started by building three custom tools that a small trading company could use for everyday operations.

#### 1. 🧮 Calculator Tool

The first tool handles mathematical calculations provided by the user.

Examples:
- `48 × 275 + 1200`
- `500 / 25`
- `(100 + 200) × 5`

Instead of directly using Python's `eval()`, I implemented a safer calculation approach using Python's `ast` module.

The implementation:
- Accepts mathematical expressions.
- Supports basic arithmetic operators.
- Rejects letters and unsupported characters.
- Handles invalid expressions with appropriate error messages.
- Includes limits to prevent excessively large calculations.

This helped me understand how to execute user-provided mathematical expressions with additional validation.

#### 2. 💱 Currency Converter Tool

Next, I created a currency conversion tool using predefined exchange rates.

The supported currencies are:

| Currency | Fixed Rate (BDT) |
|---|---:|
| BDT | 1 |
| USD | 122 |
| EUR | 130 |
| GBP | 155 |

The tool converts the source currency into BDT first and then calculates the target currency.

It also checks for unsupported currencies and negative amounts.

**Note:** These are predefined demonstration rates, not live exchange rates.

#### 3. 📦 Delivery Charge Lookup Tool

For the third tool, I created a delivery charge lookup system using a predefined price table.

| City | Delivery Charge |
|---|---:|
| Dhaka | 60 BDT |
| Chattogram | 120 BDT |
| Sylhet | 150 BDT |
| Rajshahi | 130 BDT |
| Khulna | 140 BDT |
| Barishal | 150 BDT |

The tool accepts a city name and returns the corresponding delivery charge.

If the requested city is not available in the table, it returns a friendly message instead of inventing a price.

#### 4. 🔗 LangChain Agent Integration

After developing the three tools, I registered them in a single list and connected them to an LLM using LangChain's `create_agent()`.

For the language model, I used **GPT-4o-mini through OpenRouter**.

I also designed a system prompt with specific instructions:

- Always use the calculator for mathematical calculations.
- Always use the currency converter for currency conversion.
- Always use the delivery charge tool for delivery inquiries.
- Never invent exchange rates or delivery charges.
- Avoid unnecessary tool calls.
- Provide clear and concise responses.

I tested the agent with five requests covering calculations, currency conversion, delivery charges, and a general customer response that did not require a tool.

### 🌤️ Part B: External API Integration & Error Handling

After implementing the initial tools, I extended the assistant with a fourth tool to retrieve weather information from an external API.

#### 1. Open-Meteo Weather API

I integrated the free [Open-Meteo API](https://open-meteo.com/) to retrieve current weather information based on a city name.

The implementation uses two API endpoints:

1. **Geocoding API:** Finds the city's latitude and longitude from its name.
2. **Weather API:** Retrieves weather information using those coordinates.

The tool returns:

- 🌡️ Temperature
- 💧 Relative humidity
- 💨 Wind speed
- 📍 City and country information

I tested the weather tool using two valid city names:

- Dhaka
- London

#### 2. 🔧 Updating the LangChain Agent

I added the weather tool to the existing tool list and recreated the agent with all four tools.

The assistant can now select the appropriate tool based on the user's request, including weather-related questions.

#### 3. 🛡️ Error Handling

I also tested the API with an invalid city name:

`XYZ12345UnknownCity`

To make the tool more reliable, I implemented `try-except` error handling.

The tool handles:

- API request failures using `RequestException`.
- Invalid city names by checking whether the geocoding API returns any results.
- Unexpected errors using a general exception handler.

Instead of crashing, the tool returns a user-friendly error message.

This was an important part of the project because external APIs can fail, and an AI assistant should handle those situations gracefully.

### 🔀 Part C: Building a LangGraph Workflow

The next step was to explore how to represent the same business-assistant concept as a structured workflow using LangGraph.

For this part, I implemented a transaction approval workflow with four nodes.

#### 1. Understanding LangGraph

LangGraph provides a way to build stateful workflows using three important concepts:

- **Nodes:** Individual tasks or operations.
- **Edges:** Connections that determine how execution moves between nodes.
- **State:** Stores and shares information throughout the workflow.

#### 2. 🏗️ Workflow Design

I designed four nodes:

| Node | Responsibility |
|---|---|
| `read_request` | Receives the user's request. |
| `decide_and_call` | Extracts the transaction amount and determines the required action. |
| `approval` | Requests human approval when the amount exceeds 100,000 BDT. |
| `final_reply` | Generates the final response based on the approval result. |

#### 3. 🧠 Conversation State

I defined a `BusinessState` using Python's `TypedDict`.

It stores information such as:

- User request
- Transaction amount
- Tool result
- Approval response
- Approval status
- Final answer
- Workflow execution path

This allows information to move between nodes while the workflow is running.

#### 4. 🔀 Conditional Routing

One of the most important parts of this workflow is the conditional edge.

I implemented the following business rule:

- **Amount ≤ 100,000 BDT:** The workflow proceeds directly to the Final Reply node.
- **Amount > 100,000 BDT:** The workflow routes to the Approval node before generating the final response.

The approval process uses human confirmation through Google Colab.

#### 5. 🙋 Human-in-the-Loop Approval

When a transaction exceeds the defined threshold, the workflow asks for human confirmation.

The approval node checks the response:

- `yes` → Approval status becomes `approved`.
- `no` → Approval status becomes `rejected`.

The workflow then moves to the Final Reply node.

This ensures that high-value transactions are not treated as automatically approved.

#### 6. 🧪 Workflow Testing

I tested the workflow with two transaction scenarios.

**Scenario 1: Small Transaction**

- Transaction amount: 50,000 BDT
- Approval required: No
- Execution path:

```text
START
  ↓
read_request
  ↓
decide_and_call
  ↓
final_reply
  ↓
END
```

**Result:** The transaction is within the approval limit and can proceed without additional approval.

**Scenario 2: Large Transaction**

- Transaction amount: 150,000 BDT
- Approval required: Yes
- Human response: `yes`
- Execution path:

```text
START
  ↓
read_request
  ↓
decide_and_call
  ↓
approval
  ↓
final_reply
  ↓
END
```

**Result:** Human approval is granted, and the transaction is marked as ready for further processing.

I also compared both scenarios to verify that the conditional routing behaves as expected.

**Important implementation note:** The LangGraph section demonstrates the transaction approval workflow separately from the full LangChain tool-calling agent. The `decide_and_call` node includes calculator handling and transaction amount detection; it does not execute all four LangChain tools.

### 🐛 Part D: Debugging & Evaluation

Building an AI agent also means understanding what can go wrong.

In this part, I examined three broken scenarios and implemented solutions.

#### 1. Incorrect Currency Conversion

**Problem:** The agent responds using its internal knowledge instead of calling the Currency Converter Tool.

**Solution:**
- Update the system prompt to require the currency converter tool.
- Provide a clear tool description.
- Prevent the agent from inventing exchange rates.
- Return an appropriate error if the tool fails.

#### 2. Invalid Calculator Input

**Problem:** The calculator receives natural-language input such as `price of 5 pens` and fails.

**Solution:**
- Validate the input before calculation.
- Accept mathematical expressions only.
- Reject letters and unsupported characters.
- Use `try-except` to return a friendly error message.

#### 3. Infinite Loop in LangGraph

**Problem:** The Approval node repeatedly routes back to itself, creating an infinite loop.

**Solution:**
- Connect the Approval node directly to the Final Reply node.
- Ensure the workflow has a clear execution path.
- Define an appropriate ending condition.

#### 4. ✅ Best Practices for Tool Development

I also identified five important practices for building reliable AI tools:

1. **Clear Tool Descriptions:** Each tool should have a specific description so the agent can select it correctly.
2. **Input Validation:** Validate incoming data and reject invalid inputs.
3. **Error Handling:** Handle API failures, invalid inputs, and unexpected errors.
4. **Proper Limits:** Set suitable API timeouts, calculation limits, and approval thresholds.
5. **Tool Testing:** Test valid inputs, invalid inputs, edge cases, and expected outputs.

## 📚 What I Learned

This project helped me gain practical experience with several important concepts in AI Agent development:

- Creating custom Python tools using LangChain.
- Connecting LLMs with external functions.
- Designing system prompts for reliable tool selection.
- Safely evaluating mathematical expressions using Python's `ast` module.
- Working with predefined currency conversion and delivery charge data.
- Integrating external APIs using Python Requests.
- Handling API failures and invalid user inputs.
- Understanding LangGraph nodes, edges, and state.
- Implementing conditional routing and Human-in-the-Loop approval.
- Debugging common tool-calling and workflow problems.

## 💡 My Key Takeaway

One of my biggest takeaways from this project is that building a useful AI agent requires more than connecting an LLM to a collection of tools.

The tools need clear descriptions, inputs need validation, external API failures need to be handled, and workflows need well-defined execution paths.

Working with both LangChain and LangGraph helped me understand two important sides of AI application development: **tool-based agent interaction and structured workflow orchestration.**

I'm particularly interested in exploring more advanced agent architectures and building reliable AI-powered applications that can handle practical business tasks.

## 📁 Project Structure

```text
business-assistant-chatbot-langgraph/
│
├── workflow/
│   └── business_assistant_workflow.png
│
├── business_assistant_chatbot.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/salmanfarsiali/business-assistant-chatbot-langgraph.git
   ```

2. Navigate to the project directory:

   ```bash
   cd business-assistant-chatbot-langgraph
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Configure your OpenRouter API key.

6. Run the notebook cells in order.

**🔐 API Key Configuration:** The notebook retrieves `OPENROUTER_API_KEY` from Google Colab Secrets. If you run it outside Colab, configure the key securely using an environment variable. Never upload API keys to GitHub.

**🌤️ Weather API:** The Open-Meteo integration does not require an API key, but an internet connection is required.

## 📌 Project Information

- **Project:** Business Assistant Chatbot
- **Category:** AI Agents | Generative AI | Workflow Automation
- **Cloud Model:** GPT-4o-mini
- **LLM Provider:** OpenRouter
- **Agent Framework:** LangChain
- **Workflow Framework:** LangGraph
- **External API:** Open-Meteo
- **Human Approval Threshold:** 100,000 BDT

---

### 🎯 Project Focus

This project was an important step in my journey toward becoming an AI/ML Engineer.

It gave me hands-on experience in building tool-using AI agents, integrating external APIs, managing workflow state, and implementing human approval mechanisms.

More importantly, it helped me understand how LLMs, Python tools, and workflow orchestration can work together to solve practical business problems. 
