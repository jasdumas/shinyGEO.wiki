### Pre-GSoC work
* May 16th

Here are my tasks from the proposal for week 1:

>**Task**: Improve phenotypic parameter selection method of clicking groups and adding to a input field for group comparison, which is similar to how GEO2R creates groups for comparison.

>**Method**: Utilize DataTables plugin for jQuery and its API for row highlighting and accessing data contained in the table; enable HTML tags within the ui.r script, JavaScript I() functions, and CSS to complete and “send” selections to the control panel group boxes based on their class (unselected versus selected rows). This feature will offer a more intuitive sample group selection and customization that they may already be accustomed to if coming from the GEO2R tool.

* Currently the callback functions in the `server-output.R` script enable a user to select and highlight their group for analysis but once another group (row) is clicked on, the original selection is still highlighted in the drop-down box and doesn't update with the current selection.

           callback = "function(table) {
           table.on('click.dt', 'tr', function() {
           $(this).toggleClass('selected');
           Shiny.onInputChange('rows',
           table.rows('.selected').indexes().toArray());
                                              });}" 

* The goal is to enable the user to select a group (row) for analysis, but if they need to choose (click) another group the original selection will be moved and the drop-down box in the sidebar will be updated.

* I'm learning and reviewing jQuery via [Codecademy.com](http://www.codecademy.com/en/tracks/jquery) to get a better understanding of how to modify the callback function for group selection. 

***

### Week 1 

* May 25th