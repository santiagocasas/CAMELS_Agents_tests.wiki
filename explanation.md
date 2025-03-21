Assistant: 

Okay, let's break down how this CAMELS Agents code works, focusing on the connections between the LLM, Streamlit app, and agents.

**1. Overall Structure**

The code represents a Streamlit application that leverages Large Language Models (LLMs) to assist users with tasks related to the CAMELS project (Cosmology and Astrophysics with Machine Learning Simulations). It uses a modular design, with different Python files handling specific functionalities:

*   `app.py`:  The main Streamlit application. It handles the user interface, user input, and orchestrates the calls to different agents.
*   `src/main.py`: Defines the LangGraph graph, which orchestrates the different agents (nodes) according to the user's selected task.
*   `src/parameters.py`: Defines constants, configurations, and data structures used throughout the application.
*   `src/llms.py`:  Handles the initialization and selection of the LLM based on user configuration.
*   `src/routers.py`: Contains functions that determine which agent (node in the LangGraph graph) should be called based on the user's chosen task.
*   `src/CAMELS_papers.py`, `src/CAMELS_documentation.py`, `src/literature.py`, `src/coding.py`, `src/writing.py`: Implement the specific functionalities of different agents, such as searching for CAMELS papers, answering questions about the CAMELS documentation, performing literature searches, generating code, and writing sections for papers.
*   `src/database.py`: Manages the Chroma databases used for storing and retrieving CAMELS documentation and papers.
*   `src/prompts.py`: Defines the prompts used to interact with the LLMs.

**2. LLM Integration ( `src/llms.py` )**

*   **`get_llm(state: GraphState)`:** This is the core function responsible for initializing and returning an LLM. It takes the `state` (from `src/parameters.py`) as input, which contains information about the chosen model, temperature, and API key.
*   **Model Selection:**  The function uses `if/elif/else` statements to determine which LLM to use based on the `model` parameter in the `state`. Supported models include Gemini, ChatGPT, Claude, and models served via Groq (Llama3, Gemma2, DeepSeek).
*   **API Key Handling:** The function retrieves the API key from the `state['llm']['key']`.  It then sets the appropriate environment variable (e.g., `os.environ["GOOGLE_API_KEY"]`, `os.environ["OPENAI_API_KEY"]`) so that the Langchain integrations can use it.
*   **LLM Initialization:**  Once the model is determined and the API key is set, the function initializes the LLM using the appropriate Langchain classes (e.g., `ChatGoogleGenerativeAI`, `ChatOpenAI`, `ChatAnthropic`, `ChatGroq`). The temperature is also passed during initialization to control the LLM's creativity/randomness.
*   **`standard_llm(state: GraphState, config: RunnableConfig)`:** This function provides a basic LLM interaction. It takes the user's query and memory, sends it to the LLM, and displays the result in the Streamlit app. It updates the memory with the query and the LLM's response. This function is used when the user selects the "Standard LLM" task.

**3. Streamlit App (`app.py`)**

*   **UI Elements:** `app.py` creates the Streamlit UI using functions like `st.selectbox`, `st.slider`, `st.radio`, `st.text_input`, `st.button`, and `st.chat_input`. These elements allow the user to select the LLM, set the temperature, choose a task, enter API keys, and provide feedback.
*   **Session State:**  Streamlit's `st.session_state` is heavily used to store information between app re-runs. This includes:
    *   `messages`:  A list of chat messages (user and assistant).
    *   `state`:  A `GraphState` object that stores the current state of the LangGraph graph, including memory, query, context, etc.
    *   `option`:  The selected task (1-6).
    *   `selected_llm`:  The chosen LLM model.
    *   `temperature`: The LLM temperature.
    *   `LLM_API_KEYS`: A dictionary storing the API keys for different LLMs.
*   **API Key Handling:** The app prompts the user for the API key if it's not already stored in `st.session_state["LLM_API_KEYS"]`. This ensures that the app has the necessary credentials to access the LLM.
*   **Task Selection:** The app presents the user with a set of tasks (e.g., "Write CAMELS section", "CAMELS documentation"). The selected task determines which agent will be invoked.
*   **Graph Invocation:** When the user clicks the "Select task" button, the `graph.invoke()` function (from `src/main.py`) is called.  This starts the LangGraph graph execution.  The `invoke` method passes a dictionary of parameters to the graph, including the user's query, the selected LLM and its settings, memory, and a flag indicating whether the app is running in Streamlit mode.
*   **Displaying Messages:** The app iterates through the `st.session_state["messages"]` list and displays the chat history using `st.chat_message` and `st.markdown` (for formatted text).
*   **Feedback Loop:** For the "Write CAMELS section" task, the app includes a feedback loop. After the LLM generates a section, the user is asked if they are happy with the text. If not, they can provide feedback, which is then used to refine the section in the next iteration.

**4. Agent Interaction (LangGraph in `src/main.py`)**

*   **LangGraph Graph:** The `src/main.py` file defines a LangGraph graph that orchestrates the different agents. LangGraph is a framework for building conversational and decision-making applications using LLMs.
*   **Nodes:** Each agent (e.g., `write_section_node`, `CAMELS_papers`, `CAMELS_docs`) is represented as a node in the graph. These nodes perform specific tasks, such as generating text, searching for documents, or running code.
*   **Edges:** Edges connect the nodes and determine the flow of execution. The `general_router` function decides which node to call based on the user's selected task.
*   **`general_router(state: GraphState)`:** This function acts as a dispatcher, directing the flow of execution to the appropriate agent based on the `state['option']` (which corresponds to the selected task).
*   **State Management:** The `GraphState` class (defined in `src/parameters.py`) is used to store the state of the conversation. This includes the user's query, the LLM's responses, the context, and any relevant data.
*   **Execution:** When `graph.invoke()` is called, the LangGraph graph starts executing. It moves from node to node based on the edges and the decisions made by the routers. Each node receives the current `GraphState`, performs its task, and updates the `GraphState` with the results. The updated state is then passed to the next node.

**5. Agent Details:**

*   **`src/CAMELS_papers.py`:** This agent searches for CAMELS papers related to the user's query using a Chroma database. It uses cosine similarity to find papers with abstracts that are similar to the query. The LLM is then used to determine if the abstract is a good match for the query. The agent returns a list of relevant papers with their titles, links, similarity scores, and justifications.
*   **`src/CAMELS_documentation.py`:** This agent answers questions about the CAMELS documentation using Retrieval Augmented Generation (RAG). It searches the CAMELS documentation for relevant passages, combines them with the user's query, and then uses the LLM to generate an answer.
*   **`src/literature.py`:** This agent searches for papers on the arXiv using the Semantic Scholar API. It returns a list of papers with their titles, authors, abstracts, and URLs.
*   **`src/coding.py`:** This agent generates code tailored for the CAMELS simulations. It has access to instructions about the CAMELS data format, structure, and types.
*   **`src/writing.py`:** This agent writes a CAMELS data section for a scientific paper. It can either generate a new section from scratch or improve an existing section based on user feedback.

**In Summary:**

1.  **User Interaction (Streamlit):** The Streamlit app provides the user interface for interacting with the agents. It handles user input, displays the LLM's responses, and manages the session state.
2.  **LLM Abstraction (`src/llms.py`):** The `get_llm` function encapsulates the LLM initialization and selection logic, making it easy to switch between different LLMs.
3.  **Agent Orchestration (LangGraph):** The LangGraph graph orchestrates the different agents, determining which agent to call based on the user's selected task.
4.  **Agent Logic (Separate Modules):** Each agent is implemented in a separate module, making the code modular and maintainable.
5.  **State Management (`GraphState`):** The `GraphState` class stores the state of the conversation, allowing the agents to access and update relevant information.

This architecture allows for a flexible and extensible system where new agents can be easily added and integrated into the LangGraph graph. The use of Streamlit provides a user-friendly interface for interacting with the agents.
