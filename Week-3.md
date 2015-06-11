#### June 8

* I have begun to file issues for the project which will further documentation, help with debugging and delegating tasks.

    * The method to match the **Gene Symbol** up is limited to data sets with platforms that list that specific column on GEO. I need to make sure if that is the case that the certain features of the web app are not supported since that missing information would render differential expression and survival analysis with the genes to not be accurate. Rather we should provide the an alternative if that is the case so that the user can still use some of the features of the application.
    * My task for week 2/3 was to develop a intuitive method for editing the tables. The choices are to provided a find and replace method (grep) or inline editing of values by the user ([rhandsontable](https://github.com/jrowen/rhandsontable)) - regardless of the method I will have to jump ahead and start implementing some [shinyBS: Twitter Bootstrap Component](https://ebailey78.github.io/shinyBS/) features to provide some ease of use and the ability to keep the user working inside the web application. More specifically the [Modal Window Example](https://ebailey78.shinyapps.io/Modals). **According to Wikipedia**: 
> "In user interface design, a [modal window](http://en.wikipedia.org/wiki/Modal_window) is a graphical control element subordinate to an application's main window which creates a mode where the main window can't be used. The modal window is a child window that requires users to interact with it before it can return to operating the parent application, thus preventing the workflow on the application main window. Modal windows are often called heavy windows or modal dialogs because the window is often used to display a dialog box. Modal windows are commonly used in GUI systems to command user awareness and to display emergency states, although they have been argued to be ineffective for that use. Modal windows are prone to produce mode errors."

 * I'm continuing to conduct background research on Gene Expression Analysis and Bioinformatics (an ongoing endeavor).


#### June 10

* I'm hoping to get a list together of "messy" datasets that would need to "cleaned"

#### June 11

* I mediated a error with the server = TRUE parameter

* I need to install shinyBS and get a demo (of both methods of cleaning the dataset) up and running for my meeting with Dr. Dancik tomorrow and get his opinion about which works better

* I also need/want to add some **R package features** to enable others to easily see/check/copy the code. So that someone can download the application straight from github: 
`devtools::install_github("jasdumas/GEO-AWS")`
I'll be referencing my _NEW_ R packages book by Hadley Wickham and of course Hilary Parker's [post](http://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/) on creating R packages from scratch. I'm also going to investigate adding some tests.