
### Prerequisites
1. **Install Visual Studio Code**: Download and install VS Code from [here](https://code.visualstudio.com/).
2. **Install Git**: Download and install Git from [here](https://git-scm.com/).
3. **Install LaTeX Distribution**: Install TeX Live LaTeX distribution [here](https://www.tug.org/texlive/windows.html#install)


### Step 1: Install Necessary Extensions in VS Code
1. **LaTeX Workshop**: This extension provides rich support for LaTeX in VS Code.
   - Open VS Code.
   - Go to Extensions (`Ctrl+Shift+X`).
   - Search for `LaTeX Workshop` and install it.

2. **GitLens**: This extension enhances Git capabilities in VS Code.
   - In the Extensions pane, search for `GitLens` and install it.

3. **Live Share** (Optional): For real-time collaboration.
   - In the Extensions pane, search for `Live Share` and install it.

### Step 2: Clone Your Repository
1. **Open VS Code**.
2. **Clone Git Repository** from the VS Code home page.
3. **Clone this template repository using this URL**:
   https://github.com/GB012028434_EYGS/latex_repo_template.git
4. **Select destination folder**:
   - Select folder on your C drive in a filepath that does not contain spaces. Simple filepaths are highly recommended e.g., 'C:\doc'

### Step 3: Create virtual environment
1. **Open a new terminal in VS Code**.
2. **Launch Terminal under 'Command Prompt** in top right hand corner of terminal windoe
3. **Create virtual environment using the following command**:
   python -m venv venv
4. **Install **:
   - Select folder on your C drive in a filepath that does not contain spaces. Simple filepaths are highly recommended e.g., 'C:\doc'

### Step 4: Set Up LaTeX Workshop
1. **Configure LaTeX Workshop**:
   - Open the command palette (`Ctrl+Shift+P`).
   - Search for and select `Preferences: Open Settings (JSON)`.
   - Add the following configuration for LaTeX Workshop:
     ```json
     {
       "latex-workshop.latex.tools": [
         {
           "name": "pdflatex",
           "command": "pdflatex",
           "args": [
             "-synctex=1",
             "-interaction=nonstopmode",
             "-file-line-error",
             "%DOC%"
           ]
         },
         {
           "name": "bibtex",
           "command": "bibtex",
           "args": [
             "%DOCFILE%"
           ]
         },
         {
           "name": "latexmk",
           "command": "latexmk",
           "args": [
             "-synctex=1",
             "-interaction=nonstopmode",
             "-file-line-error",
             "-pdf",
             "-outdir=build",
             "%DOC%"
           ]
         }
       ],
       "latex-workshop.latex.recipes": [
         {
           "name": "latexmk",
           "tools": [
             "latexmk"
           ]
         },
         {
           "name": "pdflatex -> bibtex -> pdflatex*2",
           "tools": [
             "pdflatex",
             "bibtex",
             "pdflatex",
             "pdflatex"
           ]
         }
       ],
       "latex-workshop.view.pdf.viewer": "tab",
       "latex-workshop.latex.autoBuild.run": "onFileChange",
       "latex-workshop.latex.clean.enabled": true,
       "latex-workshop.latex.outDir": "build",
       "latex-workshop.view.pdf.external.viewer.command": "xdg-open",
       "latex-workshop.view.pdf.external.viewer.args": [
         "%PDF%"
       ],
       "latex-workshop.view.pdf.external.viewer.enabled": true
     }
     ```

### Step 5: Create and Edit LaTeX Documents
1. **Create a New LaTeX File**:
   - Go to `File > New File` and save it with a `.tex` extension (e.g., `main.tex`).
   - Write your LaTeX code in this file.

2. **Build the LaTeX Document**:
   - Save your `.tex` file (`Ctrl+S`).
   - LaTeX Workshop will automatically build the document if `autoBuild.run` is set to `onFileChange`.
   - To manually build, open the command palette (`Ctrl+Shift+P`), search for `LaTeX Workshop: Build with recipe`, and select your desired recipe.

3. **View the PDF**:
   - LaTeX Workshop should now open the `build/main.pdf` file in a new tab within VS Code. If you want to open it with an external viewer, ensure that the `external.viewer.enabled` setting is true.

### Step 6: Use Git for Version Control
1. **Stage Changes**:
   - Open the Source Control pane (`Ctrl+Shift+G`).
   - Stage your changes by clicking the `+` icon next to the file.

2. **Commit Changes**:
   - Enter a commit message in the message box and click the `✔` icon to commit.

3. **Push Changes**:
   - Push your changes to the remote repository using the push button in the Source Control pane.

### Step 7: Collaborate with Others
1. **Pull Changes**:
   - To update your local repository with changes from the remote repository, use the pull button in the Source Control pane.

2. **Handle Merge Conflicts**:
   - If there are merge conflicts, VS Code will highlight them, allowing you to resolve them directly.

3. **Real-time Collaboration (Optional)**:
   - Use the Live Share extension to collaborate in real-time with others.

### Step 8: Automate with CI/CD (Optional)
1. **Set Up Continuous Integration**:
   - Use a service like GitHub Actions to automatically build your LaTeX documents when changes are pushed to the repository.
   - Create a `.github/workflows/latex.yml` file in your repository with the following content:
     ```yaml
     name: Build LaTeX document

     on: [push]

     jobs:
       build:

         runs-on: ubuntu-latest

         steps:
         - uses: actions/checkout@v2
         - name: Set up TeX Live
           uses: xu-cheng/latex-action@v2
         - name: Compile LaTeX document
           run: latexmk -pdf -file-line-error -interaction=nonstopmode -outdir=build main.tex
     ```

By following these steps, your LaTeX build should output the PDF to the `/build` directory, and LaTeX Workshop should link to `build/main.pdf` correctly. If you still encounter issues, please ensure that the directory structure and file paths are correct and that there are no typos in the configuration.

### Acknowledgements / further reading
This repo has been built based upon the template here:
https://github.com/xhluca/latex-vscode-template/

For installation issues, please see original installation guidance and FAQ in README of this repo.