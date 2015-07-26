### Here are my tasks for week 9:

> Task: Develop effective reproducible research features that can enable a user to generate a cumulative HTML-based report with graphics and statistical approaches taken throughout the GEO-AWS application; Allow a user to save a shiny session and upload the session and be shared across other instances of the GEO-AWS application.

> Method: Utilize object storage which is similar to a file system with the  RAmazonS3 R package for server storage. Create a report tab that aggregates the visualizations throughout the analysis, allows for user input of supporting text or notes, and explains statistical approaches taken. The MathJax JavaScript engine and the shiny function  withMathJax() will be wrapped with renderUI() functions for dynamic UI output.

***

#### July 24

* Week 8 and 9 have sort of been blurred together and the previous commit/merge address i'm going to be reactively updating the reproducible aspects of the the project. There is a great example for the [report tab](https://github.com/trestletech/shinyAce#03-knitr) from the shinyAce package on knitting together a report, which will be filled with each of the publication-ready (ggplot2) graphs that are produced with the tool and some background on the Statistical Approaches taken:
 1. Expression plots for Quality control
 1. Differential Expression strip/jitter plot
 1. Survival Analysis - Kaplan-Meier curves

* I just need to apply the template from the gdancik/GEO-AWS merge that creates the reproducible$code as a reactive values and appends the R scripted line for that particular reactive function to the shinyAce Editor tab on the tool. I'd also like to have some text box space for a potential user to add on additional information to the report.

* Also Survival Analysis is 99.9% completed on my local copy of the repo. It successfully returns the time() and outcome() columns that have been rendered using the one set of find/replace text boxes. I was having some issues with the reactivity and the sidebarPanel drop-down menus being reset after the find/replace actionButton was pushed, but I believe fixed those issues by wrapping a isolate() to remove dependency. Now the only thing left to do is remove the NA values from the rows so that the KM plot can be generated. 


#### July 25

* One more step closer to completing the Survival Analysis. This has pretty much been one of the hardest deliverables in my proposal and has spanned passed my predicted timeline in the proposal. The time and outcome columns can be simultanuously edited and the blank spaces, that I thought were NA's are now removed. I had a found some options to remove NA's that existed in the base:: such as `na.omit` and `complete.cases` and neither of those worked so I threw in a `View()` in the parse.modal reactive to get an understanding of how the table was being displayed and after googling a bit I came across this solution on [stackoverflow](http://stackoverflow.com/questions/24576470/r-remove-rows-with-empty-strings-from-data-frame-across-all-columns). So lesson of the morning is that NA &ne; NaN &ne;"" aka NULL strings


#### July 26

![](https://pbs.twimg.com/media/CK2SrKVWoAALXDM.jpg:large)