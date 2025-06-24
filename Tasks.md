# Tasks

> [!IMPORTANT]
> Don't confuse with assignments

Two types of tasks are available in the JIkvict:
1. **Single file** - a task which solution is a single file. Suitable for simple algorithms.
2. **Project** - a task which solution is a project. Suitable for more complex algorithms or tasks that require multiple files.


## Storage
All tasks are stored in the private repository. This repository should be accessible via SSH.

Repository url and SSH should be stored as environment variables.

Suggested repository structure:
```
tasks/
├── single-file-default-structure
│   ├── project structure in which all single file tasks will be wrapped
├── single-file
│   ├── task1
│   │   ├── Task1.java
│   │   ├── Task1.md
│   ├── task2
│   │   ├── Task2.java
│   │   ├── Task2.md
├── project
│   ├── task1
│   │   ├── task-source
│   │   │   ├── whole project structure
│   │   ├── Task1.md
```

> [!IMPORTANT] 
> Always use `org.jikvict.tasks` as a package name for tasks. This is required!

<details>
<summary>Single file task</summary>
Every task consists of two files:
- `Task1.java` - a file with the task default structure. It should contain a class with the same name as the task.
- `Task1.md` - a file with the task description. This file will be used in all interfaces to display the task description.

> **⚠️ IMPORTANT**
> 
> All content of any `task*` directory will be delivered to the user (It will be nicely wrapped in the project structure).

</details>

<details>
<summary>Project task</summary>
This task must have strict structure:

- `task-source` - a directory with the project source code. This directory should contain the whole project structure.
- `Task1.md` - a file with the task description. This file will be used in all interfaces to display the task description.

> **⚠️ IMPORTANT**
> 
> `task-source` contains the whole project (with gradle etc.) this will provide maximum flexibility for tasks. As it possibly can test knowledge of the user about some specific library or framework.
</details>

