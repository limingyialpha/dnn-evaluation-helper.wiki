# Users guide
The Project only runs on Windows10
(Due to unsolved bugs in "pickle" package responsible for deep neural network serialization and deserialization)
To test the functionality of the project, you should do the followings:
1. Download Git: https://git-scm.com/downloads
2. Open Command Prompt and clone the Repository with: git clone https://github.com/limingyialpha/dnn-evaluation-helper.git
3. Open the project top-level folder with the file explore and unzip the templates/templates.zip
4. Download Anaconda, open the Anaconda Navigator and create a new environment
5. In the newly created environment, install the following packages:
    1. numpy
    2. openpyxl
    3. pillow
    4. tqdm
6. After the installation of the pacakges above, activate this encironment and install the CMD.exe Prompt in this environment
7. Open the CMD.exe Prompt and change directory to the top-level directory of the cloned Repo
8. Run the following command: python -m app
9. ollow the instructions in the CMD.exe Prompt and enter the folder path where the unzipped questionnaire images are at for the both questions
10. The generated output are labelled questionnaire images and an excel file with the aggregated data