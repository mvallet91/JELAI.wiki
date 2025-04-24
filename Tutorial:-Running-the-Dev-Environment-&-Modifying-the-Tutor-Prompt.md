# Tutorial: Running the JELAI Dev Environment & Modifying the Tutor Prompt

This tutorial guides you through setting up and running the JELAI development environment on your own computer.
This setup lets you experiment with the system, including changing how the AI tutor (Juno) behaves by modifying its core instructions.

**Goal:** Run the JELAI environment locally, access JupyterLab, change the tutor's system prompt file, and see the effect.

**Audience:** Users new to the JELAI project, potentially unfamiliar with tools like Docker or command-line interfaces.

**Prerequisites:**

1.  **Docker and Docker Compose:**
    *   **What they are (simply):** Think of Docker as a way to package software (like JELAI) so it runs reliably on any computer. Docker Compose helps manage applications that have multiple parts (like JELAI's notebook server and the AI tutor components).
    *   **Installation:** You'll need both installed. The easiest way is usually to install **Docker Desktop**, which includes both Docker Engine and the Compose plugin: [https://docs.docker.com/desktop/](https://docs.docker.com/desktop/)
        *   (Alternative links if not using Docker Desktop: [Install Docker Engine](https://docs.docker.com/engine/install/), [Install Docker Compose](https://docs.docker.com/compose/install/))
2.  **Git:**
    *   **What it is:** You need Git to copy the project files to your computer. It's a tool used to track software development, but for now, you'll only use it to easily download the code for JELAI.
    *   **Installation:** [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
3.  **Ollama (Optional but Recommended):**
    *   **What it is:** JELAI uses a Large Language Model (LLM) like ChatGPT for its AI tutor features. Ollama is a tool that lets you run these powerful AI models directly on your own computer, for free.
    *   **Installation:** Follow the official Ollama setup guide from their website: [https://ollama.com/](https://ollama.com/)
        *   Download and run the installer for your operating system (Mac, Windows, Linux).
    *   **Running Ollama:** After installation, Ollama usually runs automatically as a background service (especially on Mac/Linux). There's no separate app window you need to open.
    *   **Downloading an AI Model:** Before JELAI can use Ollama, you need to download a specific AI model for Ollama to serve. The default model used by the development setup is `gemma3:4b`.
        *   **Open your Terminal:**
            *   On **Mac:** Open the "Terminal" app (you can find it in Applications -> Utilities, or search for it).
            *   On **Windows:** Open "Command Prompt" or "PowerShell" (you can search for them in the Start menu).
            *   On **Linux:** Open your distribution's default terminal application.
        *   **Type the Command:** In the terminal window, type the following command and press Enter:
            ```bash
            ollama pull gemma3:4b
            ```
            *(Note: You can configure different models using the `.env` file later, but `gemma3:4b` is the default needed for this tutorial.)*
        *   **Wait for Download:** You'll see download progress in the terminal. This can take some time depending on the model size and your internet speed.
        *   Once the download is complete, Ollama is ready in the background for JELAI to use. You can close the terminal window if you like.

*   **Note**: This setup will only work on your computer; you cannot give access to students/participants over the Internet. For that, you need the full setup described in the main README.

## Steps

**1. Get the Code**

*   Open a terminal or command prompt on your computer.
*   Navigate to where you want to store the project (e.g., your Documents folder). Use the `cd` command (e.g., `cd Documents`).
*   Clone the repository, change to the `individual` branch (that's the one we need for this Tutorial) and then go to the JELAI directory:
    ```bash
    git clone https://github.com/mvallet91/JELAI.git
    git checkout individual
    cd JELAI
    ```
    *You should now be inside the main `JELAI` project folder in your terminal.*

**2. Configure Ollama URL (Using File Explorer)**

*   The system needs to know where your Ollama service is running. We'll create a configuration file for this.
*   **Navigate in File Explorer:**
    *   Open your computer's File Explorer (Finder on Mac, File Explorer on Windows).
    *   Navigate to the `JELAI` folder you just created in Step 1.
    *   Inside `JELAI`, open the `jupyterhub-docker` folder.
    *   Inside `jupyterhub-docker`, open the `middleware` folder. *(You should now be in the `JELAI/jupyterhub-docker/middleware` directory).*
*   **Create the `.env` file:**
    *   In this `middleware` folder, create a new, empty text file.
    *   Name the file exactly `.env` (a dot followed by "env", you might need to remove a `.txt` extension if your editor adds one).
    *   **Important:** Files starting with a dot might be hidden by default on Mac or Linux. If you can't see the file after creating it, you may need to enable viewing hidden files in your File Explorer settings. (Google "how to show hidden files mac" or "how to show hidden files windows" if needed).
*   **Edit the `.env` file:**
    *   Open the `.env` file with a simple text editor (like Notepad on Windows, TextEdit on Mac, or gedit on Linux). **Do not use** complex word processors like Microsoft Word.
    *   Add the following single line to the file:
        ```
        ollama_url=http://localhost:11434
        ```
    *   *(If Ollama is running on a different machine on your network, replace `localhost` with its IP address or hostname).*
    *   *(Optional: You can also add lines here to specify different models, like `OLLAMA_RESPONSE_MODEL=another-model-name`, but for this tutorial, just the `ollama_url` is needed).*
    *   Save the file and close the text editor.
*   **(Optional) Verify in Terminal:** You can go back to your terminal (which should still be in the main `JELAI` folder) and type `ls -a jupyterhub-docker/middleware` (Mac/Linux) or `dir /a jupyterhub-docker\middleware` (Windows) to confirm the `.env` file exists there.

**3. Build and Run the Development Environment**

*   In your terminal, make sure you are still in the main project directory (`JELAI`).
*   Use this command to build the necessary components using the development configuration file:
    ```bash
    docker compose -f docker-compose-dev.yml build
    ```
    *   This might take a few minutes the first time as it downloads and sets things up.
*   Once the build is complete, start the environment:
    ```bash
    docker compose -f docker-compose-dev.yml up -d
    ```
    *   The `-d` runs it in the background. You should see messages indicating services like `middleware-dev` and `notebook-dev` are starting or running.

**4. Access JupyterLab**

*   Open your web browser.
*   Navigate to: `http://localhost:8888`
*   You might be asked for a password or token. Based on the configuration (`docker-compose-dev.yml`), use the token `dev` to log in.
*   You should now see the JupyterLab interface. You can open notebooks and use the chat panel (look for a chat icon) to interact with Juno.

**5. Modify the Tutor's Prompt**

*   Let's change how Juno introduces itself or its core instructions. The system loads these instructions from a text file **each time it generates a response**.
*   Use your **File Explorer** again to navigate to `JELAI/jupyterhub-docker/middleware/inputs/`.
*   Open the file named `ta_system_prompt.txt` with a simple text editor (like Notepad, TextEdit, gedit, or a basic code editor).
*   This file contains the main instructions for the Tutor Agent (Juno). Read through it and make a small change. For example, you could add a sentence like "Always start your response by saying 'Greetings!'." or modify how it describes its role.
*   **Save the `ta_system_prompt.txt` file** and close the editor. **No container restart is needed.**

**6. Test the Changes**

*   Go back to JupyterLab in your browser (`http://localhost:8888`). If you already have a chat open, you might want to refresh the browser page just in case, although it might not be strictly necessary.
*   Open a chat panel (or use an existing one) and send a **new message** to Juno.
*   The response to this new message should reflect the changes you made to the prompt file, as the system reads the updated file when processing your message. (Note: Changes might be subtle depending on what you modified and the LLM's interpretation).

**7. Stop the Environment**

*   When you're finished, go back to your terminal (in the main `JELAI` project directory).
*   Stop and remove the containers:
    ```bash
    docker compose -f docker-compose-dev.yml down
    ```

---

You have now successfully run the JELAI development environment, modified the core prompt file of the Tutor Agent, and seen the effect on the next interaction! You can repeat steps 5-6 to experiment further with the prompt in `ta_system_prompt.txt`.
