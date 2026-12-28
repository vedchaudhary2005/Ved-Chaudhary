
<picture>
  <img
    width="100%"
    alt="Ved Chaudhary - GenAI and Agentic AI Developer"
    src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&text=Ved%20Chaudhary&fontSize=55&fontFamily=Space%20Grotesk&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=GenAI%20%7C%20Agentic%20AI%20%7C%20Python%20Developer&descSize=18&descAlignY=58&color=0:0F172A,50:312E81,100:7C3AED">
</picture>

<p align="center">
  <a href="https://github.com/vedchaudhary2005">
    <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=600&size=21&duration=2800&pause=900&color=A855F7&center=true&vCenter=true&repeat=true&width=650&lines=Generative+AI+Developer;Agentic+AI+%26+Multi-Agent+Systems;Google+ADK+Developer;LangChain+%26+LangGraph;RAG+%26+Vector+Databases;Python+%26+FastAPI+Backend+Developer" alt="Typing animation"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ved-chaudhary-179343352/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  &nbsp;
  <a href="mailto:vedchaudhary162005@gmail.com">
    <img src="https://img.shields.io/badge/Email-7C3AED?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  &nbsp;
  <a href="https://github.com/vedchaudhary2005?tab=followers">
    <img src="https://img.shields.io/github/followers/vedchaudhary2005?style=for-the-badge&logo=github&label=Followers&color=7C3AED" alt="GitHub Followers"/>
  </a>
  &nbsp;
  <a href="https://vedportfolioo.netlify.app">
    <img src="https://img.shields.io/badge/Portfolio-Visit-00C7B7?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=vedchaudhary2005&label=Profile%20Views&color=7C3AED&style=flat" alt="Profile Views"/>
</p>

<p align="center">
  <sub>Building practical AI applications · RAG · Agentic AI · Google ADK · LangGraph · Python</sub>
</p>

---

# 🧠 About Me

I'm **Ved Chaudhary**, a BCA graduate passionate about **Generative AI, Agentic AI, LLM applications, and Backend Development**.

I enjoy building AI-powered applications that connect Large Language Models with real-world data, tools, APIs, databases, and multi-agent workflows.

My development journey started with frontend and full-stack development, gradually moving towards Python, SQL, Retrieval-Augmented Generation (RAG), LangChain, LangGraph, and Google Agent Development Kit (ADK).

Currently, I'm focused on understanding how intelligent agents work internally — how they plan tasks, use tools, maintain state, coordinate with other agents, retrieve information, and produce reliable results.

| Focus Area | Technologies & Concepts |
|:---|:---|
| **Generative AI** | `LLMs` `Gemini` `Groq` `LiteLLM` `Prompt Engineering` |
| **Agentic AI** | `Google ADK` `LangGraph` `Multi-Agent Systems` `Tool Calling` |
| **RAG & Retrieval** | `LangChain` `Embeddings` `Qdrant` `Vector Search` `PDF Processing` |
| **AI Workflows** | `SequentialAgent` `ParallelAgent` `LoopAgent` `Human-in-the-Loop` |
| **Python Backend** | `Python` `FastAPI` `REST APIs` `Async Programming` |
| **Database Systems** | `MongoDB` `MySQL` `SQLite` `Qdrant` |
| **Web Development** | `React` `JavaScript` `Node.js` `Express.js` `Tailwind CSS` |

---

# 🚀 Currently Building & Learning

I'm working towards building reliable, secure, and production-oriented AI systems.

- 🤖 Building multi-agent applications using **Google ADK**.
- 🧠 Exploring agent orchestration with **LangGraph**.
- 📄 Developing document-based **RAG pipelines**.
- 🔍 Improving retrieval quality, chunking, embeddings, and vector search.
- 🐍 Strengthening Python and FastAPI backend development.
- 🗄️ Working with SQL databases and AI-powered data analysis.
- 🔧 Exploring **MCP**, custom tools, and model integrations.
- 🔐 Learning security, validation, sandboxing, and reliable agent execution.
- 🌍 Exploring open-source contributions in the Google ADK ecosystem.

---

# ⭐ Featured Projects

## 1. 🏢 Ops Insight Agent

### Multi-Agent Business Intelligence & Operations Analytics System

An AI-powered operational analytics assistant built using Google Agent Development Kit (ADK). It allows users to ask business questions in natural language and receive verified analytical answers from structured database information.

The project uses specialized agents to plan analytical questions, execute SQL queries, verify results, generate visualizations, and prepare weekly reports.

**Architecture**

```text
                 USER QUESTION
                       |
                       v
                ROOT ROUTER AGENT
                       |
          +------------+------------+
          |            |            |
          v            v            v
     ANSWER         WEEKLY       PREFERENCES
    PIPELINE        REPORT         AGENT
          |         PIPELINE
          v            |
     QUERY PLANNER     v
          |       REPORT METRICS
          v       & COORDINATOR
    PARALLEL SQL         |
      WORKERS            v
          |         APPROVAL FLOW
          v
    CRITIC LOOP
   WRITER <-> CRITIC
          |
          v
   VERIFIED ANSWER
          |
          v
    FINAL PRESENTER
          |
          v
    REPORT / CHART
```

**Key Features**

- Google ADK multi-agent architecture.
- Root agent for routing user requests.
- Sequential, parallel, and loop-based agent workflows.
- Query planning and parallel SQL workers.
- Critic loop for numeric verification.
- Read-only SQL execution and validation.
- SQL AST validation using `sqlglot`.
- SQLite read-only connection and authorizer protection.
- Sandboxed chart generation.
- Weekly report drafting and manager approval workflow.
- User-scoped persistent preferences.
- Per-request tracing and cost tracking.
- Functional and adversarial evaluation scenarios.

**Evaluation Results**

| Evaluation | Result |
|:---|:---:|
| Functional scenarios | 8/8 PASS |
| Adversarial scenarios | 4/4 PASS |
| Total evaluation scenarios | 12/12 PASS |
| Unit tests | 23/23 PASS |

**Tech Stack**

`Python` `Google ADK` `SQLite` `SQL` `SQLGlot` `Multi-Agent Systems` `Matplotlib` `Pytest`

🔗 **Repository:** [Ops-Insight-Agent](https://github.com/vedchaudhary2005/Ops-Insight-Agent)

---

## 2. 🤖 Google ADK DevAgent Enterprise

### AI-Powered Multi-Agent Software Development Assistant

A developer assistant built using Google Agent Development Kit (ADK), Python, Groq, LiteLLM, and Model Context Protocol (MCP).

Instead of relying on a single LLM response, DevAgent uses specialized agents to generate code, review implementations, identify issues, and improve solutions through iterative collaboration.

**Architecture**

```text
                  USER
                    |
                    v
              WEB APPLICATION
                    |
                    v
                SERVER API
                    |
                    v
                ROOT AGENT
                    |
                    v
                CODE LOOP
                 LoopAgent
                    |
             +------+------+
             |             |
             v             |
         WRITER AGENT      |
             |             |
             v             |
        MCP DEVELOPER      |
            TOOLS          |
             |             |
             v             |
        GENERATED CODE     |
             |             |
             v             |
        REVIEWER AGENT     |
             |             |
             v             |
        REVIEW FEEDBACK ---+
                    |
                    v
              FINAL RESPONSE
```

**Key Features**

- Hierarchical multi-agent architecture.
- Writer and Reviewer agent collaboration.
- Iterative code generation and review using LoopAgent.
- MCP server and developer tool integration.
- Local file reading and code writing.
- Python code execution tools.
- Groq and LiteLLM model integration.
- Configurable model selection.
- MongoDB-based persistent conversation memory.
- Google OAuth 2.0 authentication.
- Human-in-the-loop approval experiments.
- Security-focused file access and execution controls.
- Browser-based developer assistant interface.

**Tech Stack**

`Python` `Google ADK` `Groq` `LiteLLM` `MCP` `MongoDB` `Google OAuth` `Multi-Agent Systems`

🔗 **Live:** [DevAgent Enterprise](https://googleadkdevagent.vercel.app/)

🔗 **Repository:** [GoogleAdk-DevAgent](https://github.com/vedchaudhary2005/GoogleAdk-DevAgent)

---

## 3. 🦜 LangGraph AI Chatbot

### Conversational AI with Graph-Based Workflows

A full-stack conversational AI application built with LangGraph, Google Gemini, Tavily, FastAPI, React, Clerk, and MongoDB.

The application handles normal conversations and uses web search when current information is required. It also maintains chat history across conversations.

**Architecture**

```text
              REACT FRONTEND
                    |
                    | SSE STREAM
                    v
              FASTAPI BACKEND
                    |
                    v
                LANGGRAPH
                    |
                    v
                GEMINI LLM
                    |
              TOOL DECISION
               /         \
              /           \
          NORMAL        WEB SEARCH
          ANSWER           |
              |            v
              |          TAVILY
              |            |
              |            v
              |       SEARCH RESULTS
              |            |
              +------------+
                    |
                    v
               FINAL ANSWER
                    |
                    v
                 MONGODB
               CHAT HISTORY
```

**Key Features**

- LangGraph-based conversational workflow.
- Google Gemini integration.
- Automatic tool-calling decisions.
- Tavily web search integration.
- FastAPI backend.
- Server-Sent Events (SSE) streaming.
- Clerk authentication.
- MongoDB conversation history.
- Separate conversation management.
- Light and dark theme support.
- Responsive chat interface.

**Tech Stack**

`Python` `LangGraph` `LangChain` `FastAPI` `Gemini` `Tavily` `MongoDB` `Clerk` `React` `SSE`

🔗 **Live:** [LangGraph AI](https://langgraphai.vercel.app/)

🔗 **Repository:** [LangGraph-ChatBot](https://github.com/vedchaudhary2005/LangGraph-ChatBot)

---

## 4. 📊 AI Data Analyst — Text-to-SQL with LangGraph

### Natural Language to SQL Analytics System

An AI-powered data analyst that allows users to interact with databases using natural language instead of writing SQL queries manually.

The system uses LangGraph to organize the complete workflow from database schema understanding to SQL generation, validation, execution, and result analysis.

**Workflow**

```text
         USER QUESTION
               |
               v
        SCHEMA RETRIEVAL
               |
               v
         SQL GENERATION
            (GROQ)
               |
               v
         SQL VALIDATION
               |
               v
         SQL EXECUTION
            (MYSQL)
               |
               v
         RESULT ANALYSIS
               |
               v
          AI RESPONSE
```

**Key Features**

- Natural-language-to-SQL generation.
- Database schema understanding.
- SQL query generation using Groq.
- SQL validation before execution.
- MySQL database integration.
- AI-powered result analysis.
- LangGraph workflow orchestration.
- Human-readable analytical responses.

**Tech Stack**

`Python` `LangGraph` `LangChain` `Groq` `MySQL` `FastAPI` `Uvicorn` `SQL`

🔗 **Repository:** [Text-to-SQL-LangGraph](https://github.com/vedchaudhary2005/Text-to-SQL-LangGraph)

---

## 5. 📄 PDF Intelligence — Python RAG

### Retrieval-Augmented PDF Question Answering

An AI-powered document assistant that allows users to upload PDF documents and ask questions about their contents.

This implementation uses Python and FastAPI with LangChain components for document loading, text splitting, embedding generation, retrieval, and LLM interaction.

**RAG Pipeline**

```text
          PDF DOCUMENT
                |
                v
          PDF EXTRACTION
                |
                v
           TEXT CHUNKING
                |
                v
         GEMINI EMBEDDINGS
                |
                v
          QDRANT STORAGE
                |
                |
         USER QUESTION
                |
                v
         QUESTION EMBEDDING
                |
                v
        VECTOR SIMILARITY SEARCH
                |
                v
        RELEVANT DOCUMENT CHUNKS
                |
                v
           GOOGLE GEMINI
                |
                v
            AI ANSWER
```

**Key Features**

- PDF document upload.
- PDF text extraction.
- Document chunking.
- Gemini embedding generation.
- Qdrant vector storage.
- Semantic similarity search.
- Context-aware question answering.
- FastAPI backend.
- React and Vite frontend.

**Tech Stack**

`Python` `FastAPI` `LangChain` `Gemini Embeddings` `Qdrant` `React` `Vite` `Tailwind CSS`

🔗 **Repository:** [LangChain-RAG](https://github.com/vedchaudhary2005/LangChain-RAG)

---

## 6. 📚 RAG-PDF — Full-Stack PDF Assistant

### Document Retrieval and Conversational AI

A full-stack PDF question-answering application using Retrieval-Augmented Generation.

Users can upload PDF files, ask questions about their content, and continue conversations with stored chat history.

**Architecture**

```text
          REACT FRONTEND
                |
                v
         EXPRESS BACKEND
                |
                v
         CLERK AUTHENTICATION
                |
                v
           PDF UPLOAD
                |
                v
         PDF TEXT EXTRACTION
            (pdf-parse)
                |
                v
           TEXT CHUNKING
                |
                v
          GEMINI EMBEDDINGS
                |
                v
          QDRANT VECTOR DB
                |
                v
          SIMILARITY SEARCH
                |
                v
         RELEVANT PDF CONTEXT
                |
                v
           GOOGLE GEMINI
                |
                v
            AI ANSWER
                |
                v
          MONGODB HISTORY
```

**Key Features**

- PDF upload using Multer.
- Text extraction using pdf-parse.
- Gemini embedding generation.
- Qdrant vector database.
- Similarity-based retrieval.
- Gemini-powered answer generation.
- Clerk user authentication.
- MongoDB conversation storage.
- Conversation management APIs.
- React-based chat interface.

**Tech Stack**

`React` `Node.js` `Express.js` `MongoDB` `Mongoose` `Qdrant` `Gemini API` `Multer` `pdf-parse` `Clerk`

🔗 **Live:** [PDF Intelligence](https://ragpdfgen.vercel.app/)

🔗 **Repository:** [RAG-PDF](https://github.com/vedchaudhary2005/RAG-PDF)

---

## 7. 🛡️ Grounded Checker

### Policy Claim Verification — Deterministic Python CLI

A lightweight Python CLI and library that checks whether an AI-generated support answer is grounded in a reference policy document.

The project explores deterministic verification instead of relying entirely on an LLM-based judge.

**How It Works**

```text
       REFERENCE POLICY
               |
               |
        AI GENERATED ANSWER
               |
               v
          CLAIM SPLITTING
               |
               v
       NORMALIZATION & SIGNALS
               |
               v
        PER-CLAIM VERIFICATION
               |
       +-------+-------+
       |       |       |
       v       v       v
   SUPPORTED PARTIAL CONTRADICTED
               |
               v
           UNSUPPORTED
               |
               v
         FINAL VERDICT
```

**Key Features**

- Sentence and claim splitting.
- Text normalization.
- Numeric value extraction.
- Negation detection.
- Supported, partial, contradicted, and unsupported verdicts.
- Required-fact checking.
- JSON output support.
- Automated tests.
- Zero external API dependency.

**Testing**

`5 automated tests passing` according to the repository README.

**Tech Stack**

`Python` `CLI` `Rule-Based Verification` `Text Processing` `Pytest`

🔗 **Repository:** [Grounded-Checker](https://github.com/vedchaudhary2005/Grounded-Checker)

---

# 🌍 Open Source & Community Work

## Google ADK Python Community

Exploring the Google ADK open-source ecosystem and working on plugin-related improvements.

### SeenRelay — Ambient Measurement for Repeated Read-Only Tool Calls

Worked on an optional ambient measurement plugin concept for repeated read-only tool calls.

**Areas of Work**

- Plugin implementation.
- Preflight checks.
- Edge-case handling.
- Read-only tool call measurement.
- Test coverage and validation.

**Local Testing Result**

```text
49 passed
```

Executed targeted tests:

```bash
python -m pytest -q \
  tests/plugins/test_seenrelay_ambient_plugin.py \
  tests/plugins/test_seenrelay_ambient_preflight.py \
  tests/plugins/test_seenrelay_ambient_edge_cases.py
```

**Note:** The 49 passing tests are from local targeted testing. This is not a claim that the work has been merged into the upstream project.

🔗 **Repository:** [google/adk-python-community](https://github.com/google/adk-python-community)

🔗 **Related Issue:** [Issue #183](https://github.com/google/adk-python-community/issues/183)

---

# 🧪 Learning Journey & Development Projects

My GitHub also contains smaller repositories and experiments that represent my development journey — from Python and frontend fundamentals to full-stack applications and AI engineering.

## 🤖 AI, Agent Development & RAG

| Repository | What It Represents |
|:---|:---|
| [Google-Adk](https://github.com/vedchaudhary2005/Google-Adk) | Hands-on Google ADK learning: tool agents, human-in-the-loop, sequential, parallel, and loop workflows. |
| [GoogleAdk-DevAgent](https://github.com/vedchaudhary2005/GoogleAdk-DevAgent) | Multi-agent AI coding assistant using Google ADK and MCP. |
| [Ops-Insight-Agent](https://github.com/vedchaudhary2005/Ops-Insight-Agent) | Multi-agent analytics, SQL safety, reporting, and evaluation. |
| [LangGraph-ChatBot](https://github.com/vedchaudhary2005/LangGraph-ChatBot) | Graph-based conversational AI and tool calling. |
| [Text-to-SQL-LangGraph](https://github.com/vedchaudhary2005/Text-to-SQL-LangGraph) | Natural language database querying with LangGraph. |
| [LangChain-RAG](https://github.com/vedchaudhary2005/LangChain-RAG) | Python-based PDF RAG with FastAPI and Qdrant. |
| [RAG-PDF](https://github.com/vedchaudhary2005/RAG-PDF) | Full-stack PDF retrieval and question answering. |
| [Grounded-Checker](https://github.com/vedchaudhary2005/Grounded-Checker) | Deterministic claim and policy verification. |
| [adk-python-community](https://github.com/vedchaudhary2005/adk-python-community) | Google ADK community repository and plugin exploration. |

## 🐍 Programming & Python Practice

| Repository | Area |
|:---|:---|
| [learning-Python](https://github.com/vedchaudhary2005/learning-Python) | Python fundamentals and practice. |
| [Number-Guessing-Game](https://github.com/vedchaudhary2005/Number-Guessing-Game) | Programming logic and beginner-level problem solving. |

## ⚛️ Frontend & React Practice

| Repository | Area |
|:---|:---|
| [Bg-Changer-Using-React](https://github.com/vedchaudhary2005/Bg-Changer-Using-React) | React fundamentals and interactive UI. |
| [Todo-List](https://github.com/vedchaudhary2005/Todo-List) | React application practice. |
| [Ai-assistant](https://github.com/vedchaudhary2005/Ai-assistant) | Frontend experimentation. |
| [Portfolio-website](https://github.com/vedchaudhary2005/Portfolio-website) | Portfolio and frontend development practice. |
| [Tailwind-practice-page](https://github.com/vedchaudhary2005/Tailwind-practice-page) | Tailwind CSS and responsive layout practice. |
| [landing-page](https://github.com/vedchaudhary2005/landing-page) | Responsive HTML, CSS, and JavaScript landing page. |

## 🌐 Full-Stack & Application Development

| Repository | Area |
|:---|:---|
| [Ecommerce](https://github.com/vedchaudhary2005/Ecommerce) | E-commerce application development. |
| [Radhika-Collection](https://github.com/vedchaudhary2005/Radhika-Collection) | Full-stack application development and feature implementation. |
| [Password-Manager](https://github.com/vedchaudhary2005/Password-Manager) | Secura password manager using React and localStorage. |

---

# 💻 Technical Stack

## 🤖 Generative AI & Agentic AI

<p>
  <img src="https://img.shields.io/badge/Google_ADK-4285F4?style=for-the-badge&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LiteLLM-FF4500?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/RAG-6A5ACD?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white"/>
  <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/MCP-6A5ACD?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/AI_Agents-8A2BE2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Multi--Agent_Systems-483D8B?style=for-the-badge"/>
</p>

## 🐍 Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
</p>

## ⚙️ Backend & APIs

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Uvicorn-499848?style=for-the-badge"/>
</p>

## ⚛️ Frontend

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white"/>
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white"/>
</p>

## 🗄️ Databases & Vector Databases

<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Qdrant-D32F2F?style=for-the-badge"/>
</p>

## 🔐 Authentication, Testing & Developer Tools

<p>
  <img src="https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white"/>
  <img src="https://img.shields.io/badge/OAuth_2.0-4285F4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/>
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
</p>

## ☁️ Deployment & Hosting

<p>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black"/>
  <img src="https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white"/>
</p>

---

# 🧭 My Learning Roadmap

My learning journey is focused on gradually moving from application development towards AI engineering and intelligent agent systems.

```text
Frontend Development
        |
        v
Full-Stack Development
        |
        v
Python & SQL
        |
        v
FastAPI & Backend Engineering
        |
        v
LLMs & Prompt Engineering
        |
        v
Embeddings & Vector Databases
        |
        v
Retrieval-Augmented Generation
        |
        v
LangChain
        |
        v
LangGraph & Agentic Workflows
        |
        v
Google ADK & Multi-Agent Systems
        |
        v
MCP, Security & Evaluation
        |
        v
Production-Oriented AI Systems
```

## 🔬 Exploring in Depth

| Area | Current Learning Focus |
|:---|:---|
| **Agent Architecture** | Agent lifecycle, tools, state, memory, planning, and orchestration. |
| **Google ADK** | Agent types, callbacks, sessions, memory, evaluation, and workflow agents. |
| **LangGraph** | StateGraph, nodes, edges, conditional routing, checkpointing, and persistence. |
| **RAG** | Chunking, embeddings, retrieval quality, metadata filtering, and grounded responses. |
| **MCP** | Tool discovery, MCP servers, client integration, and safe tool execution. |
| **Python Backend** | Async/await, FastAPI, REST APIs, streaming, and error handling. |
| **AI Security** | Input validation, SQL safety, sandboxing, access control, and prompt-injection handling. |
| **Evaluation** | Unit testing, agent evaluation, adversarial testing, and observability. |

---

# 🎓 Education

**Bachelor of Computer Applications (BCA)**  
Allahabad State University · 2023 – 2026

**Final Semester:** 72.75%

---

# 📊 GitHub Statistics

<p align="center">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=vedchaudhary2005&show_icons=true&theme=radical&hide_border=true&include_all_commits=true" alt="GitHub Stats"/>
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vedchaudhary2005&layout=compact&theme=radical&hide_border=true" alt="Top Languages"/>
</p>

<p align="center">
  <img width="75%" src="https://github-readme-streak-stats.herokuapp.com/?user=vedchaudhary2005&theme=radical&hide_border=true" alt="GitHub Streak"/>
</p>

<p align="center">
  <img width="95%" src="https://github-profile-trophy.vercel.app/?username=vedchaudhary2005&theme=radical&no-frame=true&no-bg=true&margin-w=8" alt="GitHub Trophies"/>
</p>

---

# 🎯 Goals

- Build reliable and production-oriented Agentic AI applications.
- Develop advanced RAG systems with better retrieval accuracy.
- Deepen expertise in Google ADK and LangGraph.
- Contribute meaningful improvements to open-source AI projects.
- Improve Python backend engineering and system design.
- Build secure multi-agent applications with proper testing and evaluation.

---

# 📫 Connect With Me

<p align="center">
  <a href="https://github.com/vedchaudhary2005">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/ved-chaudhary-179343352/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:vedchaudhary162005@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://vedportfolioo.netlify.app">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=google-chrome&logoColor=white"/>
  </a>
</p>

<p align="center">
  <b>Building practical AI applications with LLMs, RAG, Agentic AI & Python.</b>
</p>

<p align="center">
  <i>Thanks for visiting my GitHub profile! ⭐</i>
</p>
