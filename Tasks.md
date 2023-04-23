# Overview of the tasks file
The tasks file is a JSON file used in the Visual Studio Code (VSCode) integrated development environment (IDE) to define the tasks that can be run from the IDE. In the context of the robotics project that we are working on, the tasks file defines a set of tasks that can be used to build and manage the project.

The tasks file begins with a JSON object that includes a version property, which specifies the version of the tasks file format being used, and a tasks property, which is an array of task objects.

Each task object in the tasks array specifies a label, which is a string used to identify the task, a type property, which specifies the type of task, and a command property, which specifies the command to be executed when the task is run. The tasks file also includes options and presentation properties, which allow you to customize the behavior and appearance of the task in the IDE.

## Description of the tasks
### Project: Make
This task is defined as a shell command that runs the make_path command. The make_path command is used to build the project, and the -j option specifies the number of parallel build jobs that should be run. The task also checks if the e-puck2_main-processor library is present, and if it is not, it creates a symbolic link to the library in the project directory.

### Project: Clean
This task is defined as a shell command that runs the make_path command with the clean option. The clean option is used to remove all of the build artifacts created during the build process.

### Project: Prepare for commit
This task is defined as a shell command that runs the make_path command with the commitprep option. The commitprep option prepares the project for committing changes to the branch.

### Project: Link Library
This task is used to create a symbolic link to the e-puck2_main-processor library in the project directory. This task is defined as a shell command that checks if the library is already present, and if it is not, it creates a symbolic link to the library in the project directory.

### Project: Unlink Library
This task is used to remove the symbolic link to the e-puck2_main-processor library from the project directory. This task is defined as a shell command that checks if the library is present, and if it is, it removes the symbolic link.

### Project: Deep Clean
This task is defined as a shell command that runs the make_path command with the dclean option. The dclean option removes all of the build artifacts created during the build process, as well as any intermediate files and directories created during the build process. This task is useful when performing a clean build of the project from scratch.