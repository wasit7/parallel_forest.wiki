# Requirements
 - Python 2
 - IPython

# Setup
If you intend to run this project on local computer, please make sure that engines' working directory is the project folder.

In order to have project's directory as working directory of the engines, add this line to code in `scmaster.py`

`self.dview.execute('os.chdir("path_to_your_project_directory")')`