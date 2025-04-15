# Tutorial: Running the JELAI Dev Environment & Modifying the Tutor Prompt

This tutorial guides you through setting up and running the JELAI development environment on your own computer.
This setup lets you experiment with the system, including changing how the AI tutor (Juno) behaves.

**Goal:** Run the JELAI environment locally, access JupyterLab, change the tutor's system prompt, and see the effect.

**Audience:** Users new to the JELAI project, potentially unfamiliar with tools like Docker or command-line interfaces.

**Prerequisites:**

1.  **Docker and Docker Compose:**
    * **What they are (simply):** Think of Docker as a way to package software (like JELAI) so it runs reliably on any computer. Docker Compose helps manage applications that have multiple parts (like JELAI's notebook server and the AI tutor components).
    * **Installation:** You'll need both installed. The easiest way is usually to install **Docker Desktop**, which includes both Docker Engine and the Compose plugin: [https://docs.docker.com/desktop/](https://docs.docker.com/desktop/)
        * (Alternative links if not using Docker Desktop: [Install Docker Engine](https://docs.docker.com/engine/install/), [Install Docker Compose](https://docs.docker.com/compose/install/))
2.  **Git:**
    * **What it is:** You need Git to copy the project files to your computer. It's a tool used to track software development, but for now, you'll only use it to easily download the code for JELAI.
    * **Installation:** [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
3.  **Ollama (Optional but Recommended):**
    * **What it is:** JELAI uses a Large Language Model (LLM) like ChatGPT for its AI tutor features. Ollama is a tool that lets you run these powerful AI models directly on your own computer, for free.
    * **Installation:** Follow the official Ollama setup guide from their website: [https://ollama.com/](https://ollama.com/)
        * Download and run the installer for your operating system (Mac, Windows, Linux).
    * **Running Ollama:** After installation, Ollama usually runs automatically as a background service (especially on Mac/Linux). There's no separate app window you need to open.
    * **Downloading an AI Model:** Before JELAI can use Ollama, you need to download a specific AI model for Ollama to serve.
        * **Open your Terminal:**
            * On **Mac:** Open the "Terminal" app (you can find it in Applications -> Utilities, or search for it).
            * On **Windows:** Open "Command Prompt" or "PowerShell" (you can search for them in the Start menu).
            * On **Linux:** Open your distribution's default terminal application.
        * **Type the Command:** In the terminal window, type the following command and press Enter:
            ```bash
            ollama pull gemma3:4b
            ```
            *(Note: The `ta-handler.py` uses `gemma3:4b` and `gemma3:27b` by default. `gemma3:4b` is a reasonable starting point for testing in local. You might need to adjust this based on the final configuration in `ta-handler.py`.)*
        * **Wait for Download:** You'll see download progress in the terminal. This can take some time depending on the model size and your internet speed.
        * Once the download is complete, Ollama is ready in the background for JELAI to use. You can close the terminal window if you like.

* **Note**: This setup will only work on your computer; you cannot give access to students/participants over the Internet. For that, you need the full setup described in the main README.

## Steps

**1. Get the Code**

* Open a terminal or command prompt on your computer.
* Navigate to where you want to store the project (e.g., your Documents folder). Use the `cd` command (e.g., `cd Documents`).
* Clone the repository, change to the `individual` branch (that's the one we need for this Tutorial) and then go to the JELAI directory:
    ```bash
    git clone https://github.com/mvallet91/JELAI.git
    git checkout individual
    cd JELAI 
    ```
    *You should now be inside the main `JELAI` project folder in your terminal.*

**2. Configure Ollama URL (Using File Explorer)**

* The system needs to know where your Ollama service is running. We'll create a configuration file for this.
* **Navigate in File Explorer:**
    * Open your computer's File Explorer (Finder on Mac, File Explorer on Windows).
    * Navigate to the `JELAI` folder you just created in Step 1.
    * Inside `JELAI`, open the `jupyterhub-docker` folder.
    * Inside `jupyterhub-docker`, open the `middleware` folder. *(You should now be in the `JELAI/jupyterhub-docker/middleware` directory).*
* **Create the `.env` file:**
    * In this `middleware` folder, create a new, empty text file.
    * Name the file exactly `.env` (a dot followed by "env", you have to remove the `.txt` at the end).
    * **Important:** Files starting with a dot might be hidden by default on Mac or Linux. If you can't see the file after creating it, you may need to enable viewing hidden files in your File Explorer settings. (Google "how to show hidden files mac" or "how to show hidden files windows" if needed).
* **Edit the `.env` file:**
    * Open the `.env` file with a simple text editor (like Notepad on Windows, TextEdit on Mac, or gedit on Linux). **Do not use** complex word processors like Microsoft Word.
    * Add the following single line to the file:
        ```
        ollama_url=http://localhost:11434
        ```
    * *(If Ollama is running on a different machine on your network, replace `localhost` with its url address).*
    * Save the file and close the text editor.
* **(Optional) Verify in Terminal:** You can go back to your terminal (which should still be in the main `JELAI` folder) and type `ls -a jupyterhub-docker/middleware` (Mac/Linux) or `dir /a jupyterhub-docker\middleware` (Windows) to confirm the `.env` file exists there.

**3. Build and Run the Development Environment**

* In your terminal, make sure you are still in the main project directory (`JELAI`).
* Use this command to build the necessary components using the development configuration file:
    ```bash
    docker compose -f jupyterhub-docker/docker-compose-dev.yml build
    ```
    * This might take a few minutes the first time as it downloads and sets things up.
* Once the build is complete, start the environment:
    ```bash
    docker compose -f jupyterhub-docker/docker-compose-dev.yml up -d
    ```
    * The `-d` runs it in the background. You should see messages indicating services like `middleware-dev` and `notebook-dev` are starting or running.

**4. Access JupyterLab**

* Open your web browser.
* Navigate to: `http://localhost:8888`
* You might be asked for a password or token. Based on the configuration (`jupyterhub-docker/docker-compose-dev.yml`), use the token `dev` to log in.
* You should now see the JupyterLab interface. You can open notebooks and use the chat panel (look for a chat icon) to interact with Juno.

**5. Modify the Tutor's Prompt**

* Let's change how Juno introduces itself or its core instructions.
* Use your **File Explorer** again to navigate to `JELAI/jupyterhub-docker/middleware/`.
* Open the file `ta-handler.py` with a simple text editor (like Notepad, TextEdit, gedit, or a basic code editor if you have one).
* Look for the `final_prompt_messages` variable (around line 170 in the provided file). Inside this, find the `system` role's `content`. This multi-line string defines Juno's personality and instructions.
    ```python
    # Example snippet from ta-handler.py
    final_prompt_messages = [
         {"role": "system",
          "content": """
            You are Juno, an experienced data science and programming tutor...
            # <-- FIND THIS SECTION -->
            # You can modify the text within these triple quotes.
            # For example, add a sentence like:
            # "Remember to always be encouraging!"
            ...
            """},
            # ... rest of the prompt setup ...
    ]
    ```
* Make a small change to the text within the triple quotes (`"""..."""`). For example, add a new sentence or modify an existing one.
* Save the `ta-handler.py` file and close the editor.

**6. Apply the Changes**

* Go back to your terminal (still in the main `JELAI` project directory).
* You need to rebuild and restart the `middleware-dev` service to apply your code changes. Run:
    ```bash
    docker compose -f jupyterhub-docker/docker-compose-dev.yml up -d --build middleware-dev
    ```
    * The `--build` flag tells Docker Compose to rebuild the `middleware-dev` image using your modified `ta-handler.py` file before restarting the container.

**7. Test the Changes**

* Go back to JupyterLab in your browser (`http://localhost:8888`). You might need to refresh the page.
* Open a chat panel and interact with Juno. See if your prompt modification has changed its behavior or responses subtly. (Note: Changes might be subtle depending on what you modified).

**8. Stop the Environment**

* When you're finished, go back to your terminal (in the main `JELAI` project directory).
* Stop and remove the containers:
    ```bash
    docker compose -f jupyterhub-docker/docker-compose-dev.yml down
    ```

---

You have now successfully run the JELAI development environment, modified the core prompt of the Tutor Agent, and relaunched the system to see the effect! You can repeat steps 5-7 to experiment further.
