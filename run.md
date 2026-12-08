# Run Guide --- Parametric Bootstrap for Goodness of Fit

This guide explains how to download the project and run its R Markdown
files, interactive dashboard, and R Jupyter notebook on **Windows,
macOS, and Linux**.

## 1. Project repository

GitHub repository:

<https://github.com/PiyushKarmhe/parametric_bootstrap>

After cloning, the project folder should contain files similar to:

``` text
parametric_bootstrap/
├── dashboard.Rmd
├── Parametric_Bootstrap_Interactive.html
├── Parametric_Bootstrap.ipynb
├── Parametric_Bootstrap_Notebook.html
├── Parametric_Bootstrap_Notebook.pdf
├── Parametric_Bootstrap.Rmd
├── Parametric_Bootstrap.tex
├── Presentation.pdf
├── README.md
└── www/
    ├── favicon.html
    └── favicon.png
```

Run the commands below from the project directory unless stated
otherwise.

------------------------------------------------------------------------

## 2. Install Git

Git is required to clone the repository.

### Windows

1.  Download Git from <https://git-scm.com/download/win>.
2.  Run the installer and accept the recommended settings.
3.  Open **Git Bash**, PowerShell, or the VS Code terminal.

Check the installation:

``` bash
git --version
```

### macOS

Install Git using Apple's Command Line Tools:

``` bash
xcode-select --install
```

Alternatively, install Git from <https://git-scm.com/download/mac>.

Check the installation:

``` bash
git --version
```

### Linux (Ubuntu, Pop!\_OS, Debian)

``` bash
sudo apt update
sudo apt install git -y
```

For Fedora:

``` bash
sudo dnf install git -y
```

For Arch Linux:

``` bash
sudo pacman -S git
```

Check the installation:

``` bash
git --version
```

------------------------------------------------------------------------

## 3. Install R

R is required to run the `.Rmd` files and the R notebook.

### Windows

1.  Open <https://cran.r-project.org/bin/windows/base/>.
2.  Download and run the latest R installer.
3.  Follow the installation instructions.
4.  Open a new PowerShell or VS Code terminal.

Check the installation:

``` bash
R --version
```

If the command is not recognised, restart the terminal. If it is still
not recognised, add the R installation's `bin` folder to your Windows
`PATH`.

### macOS

1.  Open <https://cran.r-project.org/bin/macosx/>.
2.  Download the installer suitable for your Mac (Apple Silicon or
    Intel).
3.  Install R and open a new terminal.

Check the installation:

``` bash
R --version
```

### Linux

For Ubuntu, Pop!\_OS, and Debian, install the distribution's R package:

``` bash
sudo apt update
sudo apt install r-base r-base-dev -y
```

For Fedora:

``` bash
sudo dnf install R
```

For Arch Linux:

``` bash
sudo pacman -S r
```

Check the installation:

``` bash
R --version
```

> For the newest R release or distribution-specific instructions, use
> the official CRAN instructions: <https://cran.r-project.org/>.

------------------------------------------------------------------------

## 4. Clone the GitHub repository

Open a terminal and move to the directory where you want to keep the
project.

Clone the repository:

``` bash
git clone https://github.com/PiyushKarmhe/parametric_bootstrap.git
```

Move into the project directory:

``` bash
cd parametric_bootstrap
```

Check that the project files are present:

``` bash
```

On Windows PowerShell, macOS, and Linux, you can list the files with:

``` bash
dir
```

or:

``` bash
ls
```

------------------------------------------------------------------------

## 5. Install the R packages

Open the R console from the project directory:

``` bash
R
```

At the R prompt, install the packages commonly needed to render R
Markdown documents and run a Shiny flexdashboard:

``` r
install.packages(c(
  "rmarkdown",
  "knitr",
  "flexdashboard",
  "shiny",
  "ggplot2",
  "plotly"
))
```

If the notebook or R Markdown source uses additional packages, install
those packages too. For example, if the source contains
`library(package_name)`, install it with:

``` r
install.packages("package_name")
```

Exit the R console when finished:

``` r
q()
```

If R asks whether to save the workspace, choose `n` unless you
specifically want to save it.

------------------------------------------------------------------------

## 6. Run `Parametric_Bootstrap.Rmd`

This file is the standard R Markdown report. Rendering it creates an
HTML document.

From the project directory, run:

``` bash
Rscript -e "rmarkdown::render('Parametric_Bootstrap.Rmd')"
```

The rendered file will be created in the project directory:

``` text
Parametric_Bootstrap.html
```

Open the generated HTML file in your browser.

### Open the HTML output

**Windows PowerShell:**

``` powershell
Start-Process .\Parametric_Bootstrap.html
```

**macOS:**

``` bash
open Parametric_Bootstrap.html
```

**Linux:**

``` bash
xdg-open Parametric_Bootstrap.html
```

------------------------------------------------------------------------

## 7. Run the interactive dashboard (`dashboard.Rmd`)

The dashboard uses Shiny, so run it as a Shiny application rather than
rendering it as a static HTML report.

From the project directory, run:

``` bash
Rscript -e 'rmarkdown::run("dashboard.Rmd")'
```

R will start the local Shiny application and print a local address in
the terminal. Open that address in your browser.

To stop the dashboard, return to the terminal and press:

``` text
Ctrl + C
```

### Important: keep the project files together

Keep the `www` folder in the same project directory as `dashboard.Rmd`.
It contains the dashboard's favicon assets:

``` text
www/
├── favicon.html
└── favicon.png
```

Run the dashboard from the project directory so its relative file paths
and assets can be found.

------------------------------------------------------------------------

## 8. Run `Parametric_Bootstrap.ipynb` with an R kernel

The `.ipynb` file is a Jupyter Notebook. To execute its R code, install
Jupyter and register the R kernel using **IRkernel**.

### Step 1 --- Install Jupyter

You can install Jupyter with Python's `pip` if Python is already
installed.

Check Python and pip:

``` bash
python --version
python -m pip --version
```

If your system uses `python3`, use `python3` instead of `python` in the
commands below.

Install Jupyter Notebook:

``` bash
python -m pip install notebook
```

If your operating system manages Python packages externally and blocks a
system-wide pip install, use a Python virtual environment:

**Windows PowerShell:**

``` powershell
py -m venv .jupyter-venv
.\.jupyter-venv\Scripts\Activate.ps1
python -m pip install notebook
```

**macOS and Linux:**

``` bash
python3 -m venv .jupyter-venv
source .jupyter-venv/bin/activate
python -m pip install notebook
```

### Step 2 --- Install and register the R kernel

Open R:

``` bash
R
```

Run these commands in the R console:

``` r
install.packages("IRkernel")
IRkernel::installspec()
```

If you want the R kernel to be available only to your current user, use:

``` r
IRkernel::installspec(user = TRUE)
```

Exit R:

``` r
q()
```

### Step 3 --- Launch Jupyter Notebook

From the project directory, run:

``` bash
jupyter notebook
```

If that command is not found, try:

``` bash
python -m notebook
```

A browser window should open with the Jupyter file browser.

### Step 4 --- Open and run the notebook

1.  Open `Parametric_Bootstrap.ipynb`.
2.  Select the **R** kernel if Jupyter asks you to choose one.
3.  If prompted, confirm that you want to switch to the R kernel.
4.  Run cells using **Run** or **Shift + Enter**.
5.  To execute all cells, use **Run → Run All Cells**.

If the R kernel does not appear, close Jupyter, reopen R, and run:

``` r
IRkernel::installspec(user = TRUE)
```

Then restart Jupyter.

------------------------------------------------------------------------

## 9. Run the notebook in Visual Studio Code (optional)

You can also work with `Parametric_Bootstrap.ipynb` in VS Code.

1.  Install Visual Studio Code: <https://code.visualstudio.com/>.
2.  Open VS Code.
3.  Install the **Jupyter** extension.
4.  Install the **R** extension if you also want R language support in
    the editor.
5.  Open the cloned `parametric_bootstrap` folder.
6.  Open `Parametric_Bootstrap.ipynb`.
7.  Click **Select Kernel** in the top-right corner.
8.  Choose the registered **R** kernel.
9.  Run cells individually or select **Run All**.

The R kernel must be installed and registered as described in Section 8
before VS Code can use it.

------------------------------------------------------------------------

## 10. View the existing output files

The repository also includes outputs that have already been generated.
You can open these directly without rerunning the analysis:

  -----------------------------------------------------------------------------
  File                                      Description
  ----------------------------------------- -----------------------------------
  `Parametric_Bootstrap_Interactive.html`   Existing interactive HTML output

  `Parametric_Bootstrap_Notebook.html`      HTML version of the notebook

  `Parametric_Bootstrap_Notebook.pdf`       PDF version of the notebook

  `Parametric_Bootstrap.tex`                LaTeX source file
  -----------------------------------------------------------------------------

Open HTML files in a web browser. Open the PDF with any PDF reader. The
`.tex` file is source for a LaTeX document and is not itself a rendered
report.

------------------------------------------------------------------------

## 11. Common troubleshooting

### `Rscript` or `R` is not recognised

R may not be installed, or its executable directory may not be on your
`PATH`.

-   Install R from CRAN.
-   Restart your terminal after installation.
-   On Windows, ensure the R `bin` directory is included in `PATH`.

### `there is no package called ...`

Open R and install the missing package:

``` r
install.packages("package_name")
```

Replace `package_name` with the package named in the error.

### The dashboard reports that a package is missing

Install the missing package in R, then rerun:

``` bash
Rscript -e 'rmarkdown::run("dashboard.Rmd")'
```

### The dashboard cannot find an image or favicon

Run the dashboard from the project directory and make sure the `www`
folder has not been moved or renamed.

### The R kernel does not appear in Jupyter

In R, run:

``` r
IRkernel::installspec(user = TRUE)
```

Restart Jupyter and refresh the browser.

### The notebook opens but its cells do not run

Confirm that the notebook is using the **R** kernel, not a Python
kernel. Also confirm that R and IRkernel are installed.

------------------------------------------------------------------------

## 12. Quick command reference

Run these commands from the `parametric_bootstrap` project directory.

  ----------------------------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- ----------------------------------------------------------------------
  Clone repository                    `git clone https://github.com/PiyushKarmhe/parametric_bootstrap.git`

  Enter project folder                `cd parametric_bootstrap`

  Render the R Markdown report        `Rscript -e "rmarkdown::render('Parametric_Bootstrap.Rmd')"`

  Run the interactive dashboard       `Rscript -e 'rmarkdown::run("dashboard.Rmd")'`

  Start Jupyter Notebook              `jupyter notebook`

  Start Jupyter through Python        `python -m notebook`
  ----------------------------------------------------------------------------------------------------------

For the notebook, first complete the Jupyter and IRkernel installation
steps in Section 8.

------------------------------------------------------------------------

## Project authorship

**MSc Data Science for Economics and Health · University of Milan**

Prepared by **Piyush Karmhe** and **Prasiddhi Singh**

Under the supervision of **Prof. Samantha Leorato**\
Teaching Assistant: **Lorenzo Rossi**

[View this project on
GitHub](https://github.com/PiyushKarmhe/parametric_bootstrap) · [Piyush
Karmhe --- LinkedIn](https://www.linkedin.com/in/piyushkarmhe/) ·
[Prasiddhi Singh ---
LinkedIn](https://www.linkedin.com/in/prasiddhisingh/)
