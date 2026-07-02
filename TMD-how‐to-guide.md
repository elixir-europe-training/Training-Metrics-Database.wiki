This guide is intended to assist ELIXIR Training Coordinators in navigating and using the ELIXIR Training Metrics Database. 

# Section A - Upload Data

## Prepare metrics files
* Download csv templates for the metrics you want to upload [events](https://tmd.elixir-europe.org/static/data-templates/events-template.csv), [quality and demographics](https://tmd.elixir-europe.org/static/data-templates/metrics-demographic-quality-template.csv), [impact](https://tmd.elixir-europe.org/static/data-templates/metrics-impact-template.csv)
* Follow the instructions on the reference pages for each type of metric: [events](https://github.com/elixir-europe-training/Training-Metrics-Database/wiki/Reference-%E2%80%90-Event), [demographic](https://github.com/elixir-europe-training/Training-Metrics-Database/wiki/Reference-%E2%80%90-Demographic-metrics), [quality](https://github.com/elixir-europe-training/Training-Metrics-Database/wiki/Reference-%E2%80%90-Quality-metrics) and [impact](https://github.com/elixir-europe-training/Training-Metrics-Database/wiki/Reference-%E2%80%90-Impact-metrics) (links are also available in the menu to the right of this page).

NB! Make sure the delimiter used is comma.

## Upload event metrics data
All events are created by uploading a csv file with the data, even if you are only registering a single event.
* Click on ‘Upload data’ in the top menu.
* Choose the file you want to upload in the Events section.
* Click the dark green ‘Upload’ button.
* On successful upload, a message with the number of events created will be shown.
* After creating a new event, check its automatically attributed code in the 'Browse events' tab and rename the other metrics files by appending that code at the end of the file name, separated by '-' (for instance: quality_demographics-9999.csv). Alternatively, you can upload metrics for several events with a single file (bulk upload). In that case, make sure the first column (event_id) of your metrics file contains the IDs/codes of the events they refer to, and do. to append any code at the end of the file name.

## Upload short term feedback data associated with a training event (demographic and quality metrics)
* Click on ‘Browse events’ in the top menu.
* Click on ‘Upload metrics’ in the second column of the table at the row corresponding to the event you want to upload metrics for.
* Choose the file you want to upload in the Demographic and quality metrics section. Make sure the file name ends with "-event_code.csv", unless you are uploading data for several events at once (see previous section right above)
* Click the dark green ‘Upload’ button.
* On successful upload, a message will be shown.

## Upload more short term feedback data to events that already have feedback data associated with them
Upload additional short term feedback data in the same way as outlined in Section A, point 3 above. Any newly uploaded data will be added to the dataset of feedback responses for that event. Newly added data will not override data that is already associated with the event. If you would like to know how to delete data, see ‘SECTION C’ below.

## Upload long term feedback data (impact metrics)
* Click on ‘Browse events’ in the top menu.
* Click on ‘Upload metrics’ in the second column of the table at the row corresponding to the event you want to upload metrics for.
* Choose the file you want to upload in the Impact metrics section. Make sure the file name ends with "-event_code.csv", unless you are uploading data for several events at once (see Upload event metrics data section)
* Click the dark green ‘Upload’ button.
* On successful upload, a message will be shown.

# Section B - Viewing training events and associated data
## Via metrics tabs 'Event metrics', 'Demographic metrics', 'Quality metrics' and 'Impact metrics'
* Click on the desired metrics tab on the navigation menu
* Explore the metrics through tables and charts that you can filter based on event dates, types and funding, target audience and additional platforms involved by opening the Event Filters section
* You can also restrict to your node events with a dedicated switch 'Node Only' in that same Event Filters section
* You can choose your preferred chart type in that same Event Filters section
* Download event metrics data as csv using the 'Download event metrics' button at the bottom of the page and individual charts using the relevant 'Download plot as a png' buttons (small camera logo appearing when mousing over a chart).

##  Via ‘Browse events’
* Click on the ‘Browse events’ tab on the navigation menu to view a table containing all ELIXIR Training events.
* Filter and export events based on events dates, type and funding, target audience and additional platform involved by opening the 'Event Filters' section. Please note: associated feedback data cannot be viewed on ‘Browse events’.
* You can also restrict to your node events with a dedicated switch 'Node Only' in that same 'Event Filters' section

# Section C - Editing and Deleting Data

You will only be able to edit and/or delete information for events for which your Node is the main organiser. A Node is the main organiser for a particular event if that event was created by that particular Node’s account on the Training Metrics Database.

## To edit an event record

* Click on ‘Browse events’ in the top menu.
* Click on ‘Edit’ in the first column of the table at the row corresponding to the event you want to edit.
* If you don't find your event easily, you might click on the ‘Node only’ button (by opening the Event Filters section) to reduce the number of events printed on screen.
* Edit/add relevant details
* Scroll down and click ‘Update’

<!-- 
## To delete an event record

* Please note that any feedback data associated with an event will also be deleted if the event record itself is deleted. Deleting an event and any associated data is an irreversible action.
* On Dashboard, ‘Node specific info’ view, click on the ‘dustbin’ icon in the column labeled ‘Edit/ delete event details’
* You will be asked to confirm whether you would like to delete the event.
 -->

##  To delete metrics data

* Click on ‘Browse events’ in the top menu.
* Click on ‘Edit’ in the first column of the table at the row corresponding to the event you want to delete metrics for.
* If you don't find your event easily, you might click on the ‘Node only’ button to reduce the number of events printed on screen.
* Scroll down and click the ‘Delete...’ button corresponding to the metrics you want to delete (demographic, quality or impact).
* On Dashboard, ‘Node specific info’ view, click on the dustbin icon in the 'Upload/delete metrics data' column.
* Click on the data that you would like to delete (i.e. short term feedback (quality and impact metrics) or long term feedback (impact metrics)).

# Section D - Viewing, Creating, and Exporting Reports
## Events report
* Click on the 'Browse events' tab in the navigation bar to view and print reports for your Node ('Node Only' switch) and for ELIXIR Training overall.
<!-- * Click on the 'Export' button above the list of events if you need a csv export of the data. -->
## Metrics reports
* Click on the tab corresponding to the metrics you want a report on.
* Use the 'Node Only' switch if this is what you want.
* Click on the 'Export' buttons above the tables if you need csv exports of their data.

# Section E - Add new questions, question sets and question super sets
To add questions, question sets and question super sets, you need to access the admin panel of the TMD here: [https://tmd.elixir-europe.org/admin](https://tmd.elixir-europe.org/admin).
## Add new questions
To add new questions, choose Questions in the METRICS table and then click the "ADD QUESTION +" button on the top right side of the page, or just click  "+ Add" in the METRICS table on the Questions line

## Add new question sets
What is a question set? A question set is a set of questions chosen from the existing questions and grouped into a category. It allows you to create your own question sets in case the core ELIXIR question sets do not cover all your needs (for feedback, for instance).
To add new question sets, choose Question sets in the METRICS table and then click the "ADD QUESTION SET +" button on the top right side of the page, or just click  "+ Add" in the METRICS table on the Question sets line

## Add new question super sets
What is a question super set? A question super set is a set of question sets chosen from the existing question sets.
To add new question super sets, choose Question super sets in the METRICS table and then click the "ADD QUESTION SUPER SET +" button on the top right side of the page, or just click  "+ Add" in the METRICS table on the Question super sets line. Once you have added a new super set, you will see it appear as a new tab on the TMD web page. It has the same functionalities as the other metrics tabs (filtering, export...).


