#### Purpose:

This is a timeline which lists tasks and milestones to be completed beyond the Google summer of code program (ending on August 21st 2015) to complete the Gene Expression Omnibus Analysis with Shiny tool. 

Note: I also can only submit a sample of the work I've had done by 21 August, 2015 (I may need to make another branch of of the existing repo as continuation work)

####[Open Tasks](https://github.com/jasdumas/GEO-AWS/wiki/Open-Tasks) :octocat: 

#### Objective:

The focus of milestones in the timeline following the GSoC:

1. Testing / Open Tasks
1. Hosting / Deployment
1. Drafting, and writing a Manuscript to be submitted to [Bioinformatics](http://bioinformatics.oxfordjournals.org/)

***


#### 1. Testing (2-3 weeks)

**August 28 - September 11th / September 18th**

1. Complete Individual Open Tasks
1. [Manual testing](https://github.com/jasdumas/shinyGEO/wiki/Testing) of data sets that have survival information 
1. Document workflow and improve as needed / streamline
1. Automated testing of some functions using `testthat` package in particular the functions `plot.shiny.km.R` and `stripchart2.R`
1. Specific web application testing with [`RSelenium`](http://johndharrison.github.io/RSOCRUG/#1) package after being deployed (possibly for a dry run on the free shiny cloud service)
1. Cross-browser compatibility
1. Identify the cut-off of (too) large Geo Series for download limits with Shiny

_Links & Ideas_: [RSelenium: Testing Shiny Apps](http://rpubs.com/johndharrison/13408), [R packages by Hadley Wickham - I also have the book in print](http://r-pkgs.had.co.nz/tests.html)


#### 2. Hosting / Deployment (1-2 weeks)

**September 18th - September 25th / October 2nd**

1. ~~Reconfigure the current scripts in the repository with the necessary files for package deployment to Bioconductor and installation from github directly~~ :white_check_mark:
1. ~~Initiate a project on RStudio IDE~~ :white_check_mark:
1. Decide on host methods (free shinyapps.io or free shiny server or both options)
1. Host an example app on shinyapps.io for practice
1. ~~Decide on an official name~~ :white_check_mark: **shinyGEO**

_Links & Ideas_: [Shiny Documentation](http://shiny.rstudio.com/deploy/)

#### 3. Research Paper (4 weeks)

**October 2nd - October 30th**; Submit to Bioinformatics for Review on **November 1st/2nd** 

1. ~~Background Research~~ 
   1. Biology, Gene Expression, Microarray Data
   1. Existing tools and their limitations
   1. Use cases of shinyGEO and its importance
1. Writing and Revision draft with Dr. Dancik [in-progress]

_Links & Ideas_: [Instructions for Authors](http://www.oxfordjournals.org/our_journals/bioinformatics/for_authors/index.html)

#### 4. Conference / Events

**Summer 2016**

1. Poster presentation of work at [useR 2016](http://user2016.org/) - June 27 - June 30 2016 @ Stanford University, Stanford, California    
1. Sign-up to speak & present at The [International Methods Colloquium](http://www.methods-colloquium.com/#!about1/c2xn)  
1. Potentially do a small presentation for [CT Predictive Analytics meetup group](http://www.meetup.com/CT-Predictive-Analytics/) in West Hartford     

_Links & Ideas_: [NumFOCUS Small travel Grant](http://numfocus.org/projects/apply-for-grant.html), DePaul Adult Student Professional Development fund 