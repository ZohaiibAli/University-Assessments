# University Assessments

This repository contains Lab OEL, Final Lab and Quiz tasks, to show what kind of work each teacher gives.

> Use these as a reference only, do not copy-paste. Teachers and tasks can change every semester.

## Folder structure

```
All-Assesments/
└── Section-B/
    └── <Subject>/
        ├── Lab <Teacher Name>/
        │   ├── OEL.txt          (Open Ended Lab)
        │   └── FinalLab.txt     (Final Lab; code files such as .sh or .py go here too)
        └── Theory <Teacher Name>/
            └── Quiz.txt
```

The order is simple: **Section → Subject → Lab or Theory (with the teacher's name) → files**

## Available assessments (Section B)

### CCN

| Teacher | Assessment | Details |
|---|---|---|
| Lab: Miss Aminah | [OEL](Section-B/CCN/Lab%20Miss%20Aminah/OEL.txt) | The task had to be built and brought in, then it was evaluated |
| Lab: Miss Aminah | Final Lab | Details not added yet |
| Theory: Sir Sheraz | [Quiz](Section-B/CCN/Theory%20Sir%20Sheraz/Quiz.txt) | Dijkstra's Algorithm on 10 nodes; the last digit of your roll number was your source node |

### Operating System

| Teacher | Assessment | Details |
|---|---|---|
| Lab: Miss Naveera | [Final Lab script](Section-B/Operating%20System/Lab%20Miss%20Naveera/FinalLab.sh) | The second batch was given code with errors to find and fix, then run, keeping the same logic |
| Lab: Miss Naveera | [Test users](Section-B/Operating%20System/Lab%20Miss%20Naveera/FinalLab_users.txt) | Usernames for testing the script |
| Lab: Miss Naveera | OEL | Details not added yet |

**What the Final Lab script does:** it checks each username you pass to it. If the user exists, it prints their UID and shell, otherwise it shows an error. The exit code is the number of missing users.

To run it (Linux or WSL), from inside that folder:

```bash
bash FinalLab.sh $(tr -d '\r' < FinalLab_users.txt)
```

## Adding an assessment

1. Open `Section-B` (or create a folder for your section, e.g. `Section-A`).
2. Create a subject folder or use an existing one, e.g. `Operating System`.
3. Inside it, create a `Lab <Teacher Name>` or `Theory <Teacher Name>` folder, e.g. `Lab Miss Naveera`.
4. Name the file after the assessment: `OEL.txt`, `FinalLab.txt`, `Quiz.txt`, `Mid.txt`.
5. Write what the task was, how it was evaluated, and any tips. If there is code, add the code file too.
6. Add your entry to the tables above.

Note: Git does not save empty folders, so keep at least one file in each folder.
