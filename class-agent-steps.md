Assistant: 

Okay, let's outline the steps to adapt this CAMELS Agents code to work with CLASS (Cosmological Linear Anisotropy Solving System) data and tasks.  The key is to understand the existing structure and then replace the CAMELS-specific parts with CLASS-related components.

**1. Project Setup and Requirements Analysis:**

*   **Create a New Project:** Start by creating a new directory for your CLASS-focused agent project.  A good name might be `CLASS_Agents`.
*   **Copy and Adapt the Code:** Copy the entire CAMELS Agents code structure into your new `CLASS_Agents` directory. This gives you a working foundation to modify.
*   **Analyze CLASS Use Cases:**  Think about how you want users to interact with CLASS data and simulations. What tasks should the agents perform?  Examples:
    *   Generating CLASS input parameter files.
    *   Running CLASS simulations.
    *   Analyzing CLASS output data (e.g., power spectra, CMB spectra).
    *   Searching CLASS documentation.
    *   Writing sections for papers that describe how CLASS was used.
*   **Gather CLASS Documentation:** Download the CLASS documentation and any relevant example code or tutorials. You'll need this to create the RAG (Retrieval Augmented Generation) components.
*   **Identify CLASS-Related APIs or Libraries:** Determine what Python libraries or APIs you'll need to interact with CLASS.  Likely candidates include libraries for reading CLASS output files, or potentially a wrapper to run CLASS from Python (if one exists).

**2. Code Modifications (Component by Component):**

*   **`src/parameters.py`:**
    *   **Update `CAMELS_docs_path`:** Change this to point to the directory containing your CLASS documentation files.
    *   **Modify Chroma Parameters:** You might want to rename `collection_name_docs` and `persist_directory_docs` to be CLASS-specific (e.g., `CLASS_docs` and `class_docs_database`).
    *   **Add CLASS-Specific Parameters:** If you have settings related to running CLASS simulations (e.g., path to the CLASS executable, default parameter values), add them here.
    *   **Rename `CP` class:** rename it to `CLP` and change the description
*   **`src/database.py`:**
    *   **Update `get_db_CAMELS_docs`:** Modify the `DirectoryLoader` to load your CLASS documentation files (e.g., `*.txt`, `*.pdf`, `*.rst`).
    *   **Adapt the Text Splitting:**  Adjust the `chunk_size` and `chunk_overlap` parameters of the `RecursiveCharacterTextSplitter` to suit the structure of your CLASS documentation.
    *   **Create `get_db_CLASS_papers` function:** to store the papers related to CLASS.
*   **`Input_Text/`:**
    *   **Rename `CAMELS_section.txt`:**  Rename this to `CLASS_description.txt` and update its content with a description of the CLASS code and its capabilities.
    *   **Rename `CAMELS_coding.txt`:**  Rename this to `CLASS_coding.txt` and update its content with information about CLASS input parameters, output data formats, and any relevant coding guidelines.
    *   **Rename `CAMELS_paper_links.py`:**  Rename this to `CLASS_paper_links.py` and update the list of links to point to papers that use or discuss CLASS. Remember to update the `update_db_CLASS_papers.py` to reflect these changes.
*   **`src/llms.py`:**
    *   **No immediate changes:** The LLM integration itself should remain the same.
*   **`src/prompts.py`:**
    *   **Update Prompts:** Modify the prompts in `write_section_prompt`, `improve_section_prompt`, `RAG_prompt`, and `coding_prompt` to be more relevant to CLASS.  For example, in `coding_prompt`, emphasize CLASS-specific instructions and data formats.
    *   **Consider CLASS-Specific Prompts:** You might need to add new prompts for tasks like generating CLASS parameter files or interpreting CLASS output.
*   **Agent Modules ( `src/CAMELS_documentation.py`, `src/CAMELS_papers.py`, `src/literature.py`, `src/coding.py`, `src/writing.py` ):**
    *   **Rename and Refactor:** Rename these files to reflect CLASS-specific tasks (e.g., `src/class_documentation.py`, `src/class_parameter_generation.py`, `src/class_analysis.py`, `src/writing_class_section.py`).
    *   **Implement CLASS Logic:**  This is where you'll spend the most time.  Inside each agent module, replace the CAMELS-specific code with code that interacts with CLASS, CLASS data, or CLASS documentation.  For example:
        *   In `src/class_documentation.py`, modify the `CAMELS_docs` function to query the CLASS documentation database and generate answers related to CLASS.
        *   In `src/class_parameter_generation.py`, create a new agent that generates CLASS input parameter files based on user specifications.
        *   In `src/class_analysis.py`, develop an agent that analyzes CLASS output data (e.g., reads power spectra and identifies key features).
        *   In `src/writing_class_section.py`, adapt the `write_section_node` function to generate text describing how CLASS was used in a scientific paper.
*   **`src/main.py`:**
    *   **Update Node Names:** Rename the nodes in the LangGraph graph to reflect your new CLASS-specific agents (e.g., `write_class_section_node`, `class_documentation`, `class_parameter_generation`).
    *   **Adjust Edges:**  Modify the edges to connect the nodes in a way that makes sense for your CLASS-related workflows.
*   **`src/routers.py`:**
    *   **Modify Router Logic:** Update the `general_router` function to route requests to the appropriate CLASS agent based on the user's selected task.
*   **`app.py`:**
    *   **Update UI Elements:**  Modify the Streamlit UI to reflect your new CLASS-specific tasks and options.
    *   **Change Task Options:** Update the `selected_task` radio buttons and the `task_options` dictionary to reflect the tasks you've defined for CLASS.
    *   **Adapt Instructions:** Update the instructions at the top of the page to reflect the new tasks and LLMs.

**3. Testing and Refinement:**

*   **Incremental Testing:**  Test each agent module individually as you develop it. Use small, focused tests to ensure that each component is working correctly.
*   **End-to-End Testing:**  Once you have all the components in place, test the entire system from the Streamlit UI to the LLM and back.
*   **Refine Prompts and Logic:**  Iterate on your prompts and agent logic to improve the accuracy and usefulness of the agents.
*   **Error Handling:**  Implement robust error handling to gracefully handle unexpected situations (e.g., invalid CLASS parameters, API errors).

**Key Considerations:**

*   **Data Structures:** Carefully design the data structures used to represent CLASS data (e.g., parameter files, output spectra). This will make it easier to pass data between agents.
*   **Asynchronous Execution:**  If running CLASS simulations is time-consuming, consider using asynchronous execution to avoid blocking the Streamlit UI.
*   **Documentation:**  Document your code thoroughly, especially the agent modules and the LangGraph graph.
*   **Dependencies:**   Make sure you list the new dependencies (related to CLASS) in `setup.py` and `requirements.txt`.

**Where to Start:**

1.  **Set up the new project directory and copy the CAMELS Agents code.**
2.  **Modify `src/parameters.py` and `src/database.py`** to handle the CLASS documentation.
3.  **Adapt the `CAMELS_documentation.py` agent** to work with the CLASS documentation.
4.  **Create the basic UI in `app.py`** to select the CLASS documentation task.
5.  **Test this initial setup.** This will give you a basic working example of RAG with CLASS documentation.
6.  **Then, start working on the other agents** and the more complex tasks.

By following these steps, you can create a powerful set of AI agents to help users work with CLASS data and simulations. Remember to break down the problem into smaller, manageable tasks, and test your code frequently.
