#### Here are my tasks for Week 10:

> Task: Develop and establish a clean UX (user-experience) with features that are intuitive to the targeted average user; Include help features and step-wise instructions throughout the analysis and custom error messages.

> Method: Incorporate the shinyBS R package features for popup alerts, progress bars and tool-tips. This feature will act as a personal assistant for the user to ensure the proper usage of the web application leading to comprehension of the analysis.


***


#### July 28

* So I'm a bit ON and OFF schedule as far as the proposal. This week will be focused in the reproducible research components and incorporating some enhancements into some of the existing plots/functionality. The tasks of adding a clean UX has been interwinded from the beginning of the program with the early implementation of shinyBS and the DT package. I will try and document other shiny Bioinformatics applications and their use of UX and apply similar approaches as needed in our tool.

**Ideas about the KnitR report:**

* Since this report is only intended as a display (and even offering options to the user to download the report file as PDF/HTML/MS Word), I would like to have a hidden `aceEditor()` where code is not seen as much even though the code is inline with the report, the editor would be `readOnly=T` and overkill with our approach.

* if we end up needing to display the aceEditor() for the report tab, we could reduce the size and make the report on top, or some side-by-side configuration

* Could we just utilize the existing plot outputs - that would be easier and more along the lines of what the report feature is intended for (Statistical & graphical Summary of the tool for Biologists/Life Science researchers)? for example just taking the plots on the other tabs and displaying them on the report tab?