# starter-repo
Starter repo for CSCI211

# Repo Contents
* `.devcontainer/`
  * When Codespaces are created from this repo, this file ensures that the workspace environment matches the testing environment used by INGInious.
* `211/`
  * This directory contains subdirectories for labs and programming assignments. Subdirectories contain Makefiles, tests, and starter code (varies depending on the assignment).
  * You are encouraged to create and edit files directly inside these subdirectories. The `211` directory is where you will spend most of your time when using the starter-repo.
* `bin/`
  * This directory contains scripts that can help you test your code. For more details on using these scripts, see the [CSCI211-Course-Materials Testing Assignments guide](https://github.com/shelleywong/CSCI211-Course-Materials/blob/main/guides/testing.md).
  * The run_tests script is run with an executable, in a lab or program directory that contains a `tests` folder. It creates a new directory called `results` with your standard output, standard error output, and exit status for each test. It then compares your results with the expected results in the `tests` folder.
  * The vd script shows vimdiff output comparing the expected test standard output and your results standard output for a specific test.
  * The vde script shows vimdiff output comparing the expected test standard error output and your results standard error output for a specific test.
* `.gitignore`
  * Among other things, the .gitignore is set up to ignore files that should NOT be added to the repo, including generated files like executables and object files. It makes sure that source code, Makefiles, testing scripts, and test input/output files ARE included in the repo.
* `LICENSE`
  * MIT open-source license.
* `README.md`
  * Guide to the contents of this repo.
