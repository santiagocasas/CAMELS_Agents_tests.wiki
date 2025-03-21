Assistant: 

Okay, let's figure out how to test the initial embedding of the documentation into the RAG (Retrieval Augmented Generation) system. The goal is to ensure that the documentation is being loaded, chunked, and embedded correctly into the Chroma database *before* you start building the full agent workflow.

Here's a focused approach:

**1. Isolate the Database Creation Code:**

The core logic for creating the Chroma database is in `src/database.py` within the `get_db_CAMELS_docs` function. Specifically, these lines are responsible for loading, chunking, and embedding the documents:

```python
        # check if database exists
        if not os.path.exists(state['persist_directory']):
            
            # Load and process documents if DB doesn't exist
            docs = DirectoryLoader(state['CAMELS_docs_path'], glob="*.rst").load()
            text_splitter = RecursiveCharacterTextSplitter(
                chunk_size=state['chunk_size'], 
                chunk_overlap=state['chunk_overlap'])
            splits = text_splitter.split_documents(docs)
            
            _db_CAMELS_docs = Chroma.from_documents(
                splits, 
                embedding=embeddings,
                collection_name=state['collection_name'], 
                persist_directory=state['persist_directory'])
```

**2. Create a Test Script:**

Create a new Python script, for example, `test_embedding.py`, in the main project directory ( `/home/santiago/CosmoProjects/AIAgents/CAMELS_Agents_tests/` ) with the following code:

```python
import os
import sys
sys.path.append("src/")  # Add the 'src' directory to the Python path
from database import get_db_CAMELS_docs
from parameters import initial_graph_state

def main():
    # Get database parameters from initial state
    state = initial_graph_state['db']
    docs_path = state['CAMELS_docs_path']
    persist_directory = state['persist_directory']
    print(f"Docs path: {docs_path}")
    print(f"Persist directory: {persist_directory}")

    # Delete the database if it exists, to force a rebuild
    if os.path.exists(persist_directory):
        print(f"Deleting existing database at {persist_directory}")
        import shutil
        shutil.rmtree(persist_directory)

    # Call the function to (re)create the database
    db = get_db_CAMELS_docs()

    # Verify that the database has been created
    if os.path.exists(persist_directory):
        print("Database creation successful!")
    else:
        print("Database creation failed!")

    # Perform a simple similarity search to check the contents
    query = "What are CAMELS simulations?"
    results = db.similarity_search_with_score(query, k=3)

    print("\nResults of similarity search:")
    for doc, score in results:
        print(f"Score: {score}")
        print(f"Content: {doc.page_content[:200]}...")  # Print first 200 characters
        print(f"Metadata: {doc.metadata}\n")

if __name__ == "__main__":
    main()
```

**Explanation:**

*   **`import` Statements:** Imports necessary modules.  Critically, it appends "src/" to the `sys.path` so that the script can find the modules in the `src` directory.
*   **Database Path Display:**  Prints the paths being used for the documentation directory and the database persistence directory.  This helps confirm that the script is using the correct locations.
*   **Database Deletion (Optional but Recommended):**  Deletes the database if it already exists. This forces the code to reload and re-embed the documents, ensuring that your changes are reflected. *This is important if you have made changes to your documentation or the embedding parameters.*
*   **`get_db_CAMELS_docs()` Call:** Calls the function that creates or loads the Chroma database.
*   **Verification:** Checks if the database directory was created.
*   **Similarity Search:** Performs a simple similarity search to retrieve documents related to a test query. This confirms that the documents are being embedded and that the similarity search is working.
*   **Output:** Prints the results of the similarity search, including the score, the first 200 characters of the document content, and the metadata.  This allows you to inspect the contents of the database and verify that the documents are being loaded correctly.

**3. Configuration:**

*   **Verify Paths:** Double-check that the `CAMELS_docs_path` in `src/parameters.py` points to the correct directory containing your CAMELS documentation files.  It's currently `/mnt/home/fvillaescusa/software/CAMELS/docs/source`.
*   **Credentials:** Make sure you have the necessary credentials set for the embedding model (Vertex AI). The original code uses Vertex AI embeddings, so you'll need the `GOOGLE_APPLICATION_CREDENTIALS` environment variable set correctly, as described in the `README.md`.

**4. Run the Test Script:**

Open a terminal in the main project directory and run the script:

```bash
python test_embedding.py
```

**5. Analyze the Output:**

*   **Check for Errors:**  Look for any error messages during the execution of the script.  Common errors might include file not found errors (incorrect paths), API authentication errors (missing credentials), or Chroma database errors.
*   **Verify Database Creation:**  Confirm that the "Database creation successful!" message is printed.
*   **Examine Similarity Search Results:**  Carefully examine the output of the similarity search.
    *   **Scores:**  Are the scores reasonable?  Higher scores indicate a better match.
    *   **Content:**  Does the content of the retrieved documents seem relevant to the query?
    *   **Metadata:**  Is the metadata (e.g., source file names) correct?

**Troubleshooting:**

*   **Incorrect Paths:**  Double-check the `CAMELS_docs_path` in `src/parameters.py` and ensure that it points to the correct directory containing your documentation files.
*   **Missing Credentials:**   Verify that the `GOOGLE_APPLICATION_CREDENTIALS` environment variable is set correctly and that the JSON file it points to is valid.
*   **Chroma Errors:**   If you encounter errors related to Chroma, check the Chroma documentation for troubleshooting tips.  Make sure you have the correct version of Chroma installed and that there are no conflicts with other libraries.
*   **Empty Database:**   If the database is created successfully but the similarity search returns no results, it could indicate that the documents are not being loaded or embedded correctly.  Check the document loader and text splitter parameters to ensure that they are appropriate for your documentation files.

This approach allows you to test the database creation and embedding process in isolation, making it easier to identify and fix any problems. Once you've verified that the embedding is working correctly, you can move on to testing the full agent workflow.
