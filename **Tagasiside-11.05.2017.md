We have reviewed the latest app version. We have listed some areas of improvements:
 
IN GENERAL
Interface looks good.
As mentioned before, filtering should have dependencies in it. In other words if a certain service group name is selected only those service short names which belong to that service group should be selectable.
Same for the selectable Validation short names, which should be based upon the service group name & service short name. In this way we will avoid long list of selectable service short names, validation short names and validation rules.
 
So real world example:
In a location based, navigation services, when selected Tallinn, only district of Tallinn appear. When Tartu selected, only districts of Tartu.
Next level when Nõmme (Tallinn district) selected, only streets of Nõmme appear etc..till you end up with lowest level.
 
In same fashion this application should be made for Service Group name, Service Short name, Validation Short name, Validation Rule
 
Are the filters in the correct order?
 
Placement filters left:
* Service Group name
* Service Short name
* Validation Short name
* Validation Rule
* Data Quality Metric --> Data Quality Dimension
* Metric Type
 
Placement filters Right:
* Country
* Start date
* End date    
 
-Change the placement and rename Data Quality Metric in Data Quality Dimension.
-Add Validation Rule and here list of validation rule names should be selectable.
 
 
Does the new "Generate ... Chart" button make sense to you?
 
Please separate the generate from the chart button. It was unclear for us, not intuitive.
 
Are the filters with the names that you want? ("Validation shortname", "Service" (should it also be "Service shortname"?) and so on)
See above.
 
When using drill-down the "measure" field now shows if it is in percentage or not and the row and column numbers have been removed.
 
Yes, this is fine.
However we would like to see next to the % how many total rows (count) and errors (count) we are facing. Cause a percentage does not communicate the weight of this rule. Amounts do.
 
The charts can now be closed from top right corner of each chart.
 
Great! It would be good if the active (last generated) chart would be made visible, so it stands out of the rest. Adding a frame around it..?
 
We also added a new chart called "Bubble".
 
Yes, we noticed. Make the bubbles smaller. I assume you would like to communicate with this chart any patterns /trends.  Why not having the timeline on the X-axis?
Also the information when hovering over bubbles is duplicated, please check what can be done to improve.
DQ dimension is not taken into account when bubble chart is generated. Any dimension could be selected but it will always give same result, which is probably all dimensions.
 
Are the colors for donut charts suitable - orange for OK and red for ERROR
 
No, this needs to be changed. GREEN --> OK ; RED --> NOT OK
 
We renamed "All" to "BB" in Country filter.
 
This should be “PB” (Pan-Baltic).
 
We renamed the "Home" page to "Overview" and when hovering over the charts on that page there are tooltips. That page will change but we would like as many ideas and problems from you as you can come up with, even if you have already mentioned them to us.
 
Overview is fine.
Drill down needs to be set up.
Brining forward description is nice. Change accuracy description into:
How accurate is the data to the source? --> This accuracy is the degree to which data correctly describes the "real world" , in Swedbank is the “real world”: source systems or any reference database.
 
 
Other comments & reminders:
 
-        Error counts (DQ ERR) should be visualized over periods with line or bar charts!
-        KPI s can be visualized with donuts or for trends (over periods) with lines
-        In the drill down,
o   write iso Measure result as count/ % just “measure (count)” and measure(%), it will bring length down.
o   What is service nr?
o   Drill down will only be till Service shortname level? What about lower levels (validation shortname > validation rule)?
o   Optimal: We should be able to drill down to validation rule level, validation rule nr + validation rule name  as extra fields in drill down
o   Add period start date and period end date
-        Complete vs Incomplete ; Conform vs Non-conform; Accurate vs Inaccurate ; Consistent vs Inconistent, etc...
-        Small change overview: Make it Data Quality Overview iso Data quality overview
-        Overview: would be good to have it customized to specific users, that can be selected what service group > service shortname >validation always needs to be generated. So everyone has his customized overview.
-        Start date/ end date --> some fixed date periods should be made selectable next to the customized dates, like last previous business day, last 7days, last 30 days, previous month.