I would like to have a skills which will run in CodeBuddy IDE. This skills would be an enhancement for spec-kit while being used in a large project.

##The problem what we are encounting
Usually in an enterprise, an IT project is more complex than an application, and it would be splitted to multiple sub modules, which are in multiple layers of sub folders accordingly for purpose, such as responsibility, functionality, and reusability. 

But in spec-kit, all sub modules have to share the same copy of specs, which is in the top level of project, and this cause several problems as below.



1. The specs would become very huge as new features added. Any change would involve the whole spec and make context very large.
2. The implement of new feature may need contribution from multiple sub modules, so it has to be broken down to many sub requirements accordingly. A same copy of whole spec is difficult to reflect this requirement details.
3. A project usually involve tens of members and play different roles. Each member often be the expert of part but not all. Always keep a whole picture of spec won't help them to focus on his or her scope.
4. A same copy of spec make it difficult to reuse part of its functionality or modules in other projects.

So I need your help to implement a CodeBuddy Skills, which is an enhancement of spec-kit in multiple modules project.

##Precondition
1. The project had been initialized by spec-kit

##Function Requirements
1. If user add any reference to any sub folder, use its as working folder. Otherwise, use the top level folder as working folder.
2. When user want to execute speckit.* command with any input, enter the folder provided by item 1 and execute the command in termial below single task mode with all input, except speckit.constitution. The project **MUST** keep **ONLY ONE** copy of constitution.
3. If speckit.* command would like to refer to other spec.md, you should combine all existing ones from working folder to the top level foldder.