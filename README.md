# **🕵️‍♂️ Hybrid AI Research Agent (Free Tier Optimized)**

An autonomous multi-agent system built with **CrewAI** that performs deep market research for **multiple industries** across **multiple locations**.

It is engineered to be **100% Free Tier friendly** (No Credit Card required APIs) and includes a built-in **Budget Tracker** to ensure you never hit rate limits.

## **🌟 Key Features**

* **🧠 Hybrid Architecture:**  
  * **Scout Phase:** Uses **Serper (Google)** to find company names & URLs instantly (\<1s latency).  
  * **Research Phase:** Uses **Tavily AI** to deeply read website content and extract contact details (Email, Phone, Services).  
* **🌍 Multi-Domain & Multi-Location:**  
  * Input: *"AI and Real Estate startups in Bangalore and Mumbai"*  
  * Logic: Automatically generates a Cartesian Product (AI x Bangalore, AI x Mumbai, Real Estate x Bangalore...) to ensure 100% coverage.  
* **💸 Smart Budget Tracking:**  
  * Includes a persistent budget\_tracker.json that logs every API call.  
  * Warns you how many free credits (Serper: 2,500, Tavily: 1,000) you have left.  
* **🛡️ Native File Management:**  
  * Uses a custom Python-based file writer to save JSON reports securely.  
  * Prevents duplicate research by checking if a file exists before starting.

## **🏗️ Architecture**

The system uses a sequential crew of specialized agents:

1. **Strategist Agent:** Decomposes complex user queries into specific search targets.  
2. **Discovery Agent (Scout):** Uses Google Search (Serper) to build a master\_lead\_list.json containing valid URLs.  
3. **Researcher Agent (Sniper):** Visits each URL (via Tavily) to scrape specific contact info.  
4. **Librarian Agent:** Validates data and saves structured JSON reports to the research\_output/ folder.

## **📦 Prerequisites**

You need Python 3.10+ and the following free API keys (No Credit Card Required):

1. **Google Gemini API:** [Get Free Key](https://aistudio.google.com/) (The Brain)  
2. **Serper.dev API:** [Get Free Key](https://serper.dev/) (The Scout \- 2,500 free queries)  
3. **Tavily AI API:** [Get Free Key](https://tavily.com/) (The Researcher \- 1,000 free queries)

## **🚀 Installation**

1. **Clone the repository:**  
   git clone \[https://github.com/yourusername/AI\_Research\_Agent.git\](https://github.com/yourusername/AI\_Research\_Agent.git)  
   cd AI\_Research\_Agent

2. **Create a Virtual Environment (Optional but recommended):**  
   python \-m venv .venv  
   \# Windows:  
   .venv\\Scripts\\activate  
   \# Mac/Linux:  
   source .venv/bin/activate

3. **Install Dependencies:**  
   pip install "crewai\[tools\]" langchain-community tavily-python requests python-dotenv

4. Configure Environment:  
   Create a .env file in the root directory and add your keys:  
   GEMINI\_API\_KEY=your\_gemini\_key\_here  
   SERPER\_API\_KEY=your\_serper\_key\_here  
   TAVILY\_API\_KEY=your\_tavily\_key\_here

   \# Telemetry settings to speed up execution  
   CREWAI\_TELEMETRY\_OPT\_OUT=true  
   OTEL\_SDK\_DISABLED=true

## **💻 Usage**

1. Open the Jupyter Notebook:  
   jupyter notebook Hybrid\_Agent.ipynb

2. Run the cells sequentially.  
3. When prompted, enter your research query (e.g., *"Solar energy companies in Texas"*).  
4. The agent will:  
   * Print the current API budget.  
   * Find companies and save a master list.  
   * Deep dive into each company and save individual JSON reports in research\_output/.

## **📂 Project Structure**

AI\_Research\_Agent/  
├── .venv/                 \# Python Virtual Environment  
├── logs/                  \# Execution logs  
├── research\_output/       \# 🟢 ALL RESULTS GO HERE  
│   ├── master\_lead\_list.json  
│   └── \[company\_name\]\_report.json  
├── .env                   \# API Keys (Not committed to Git)  
├── .gitignore             \# Git ignore file  
├── budget\_tracker.json    \# Persistent API usage log  
└── Hybrid\_Agent.ipynb     \# Main Application Code

## **🤝 Contributing**

Feel free to fork this project and submit pull requests. Major changes to the agent logic or new tool integrations are welcome\!

## **📜 License**

This project is open-source and available under the MIT License.

\#\#\# 💡 Pro Tip for GitHub  
When you push this to GitHub, make sure you \*\*DO NOT\*\* upload your \`.env\` file (which contains your secret keys).

Check your \`.gitignore\` file and ensure it has these lines:  
\`\`\`text  
.env  
.venv/  
research\_output/  
logs/  
budget\_tracker.json

This keeps your API keys safe and your repository clean\!