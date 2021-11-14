## Manual daily update
* System will send an email with a link to update the daily update so that all daily updates will have a common format
* System will send reminders to send the daily update after a configured time.
* Backend future to view the daily updates of the given user for a given time range.

## Task management, planning, and status update
Required feature development mainly for the following tasks
* Create project task status
* Create new tasks and sub-tasks
* Task planning (timeline) for each status
* Task status update

## Notifications and reminders related to task management
* Notifications based on the task status update
* Reminders based on the task time planing

## System generated daily update
* In the first milestone system added support for the manual daily update process
* With this step system will add an auto-generated content in addition to the manual content
* That means the user can add whatever the manual content wanted. But in addition to that system will add auto-generated content based on the task status update and timeline 

## Gantt Chart
* Since the system has task level information about the time planning and status update, it can generate a Gantt chart to visualize
  * time planning and current status of the development and a comparison 
  * current resource allocation
  * resource level task allocation

## Release Management
* After creating a new release, release-ready tasks can be tagged to a non completed release
* States of the release will be decided based on the status of the related tasks
* Release completion email
  * concept of this is something related to the daily update email
  * users can add a manual content and the system will add a auto-generated content based on the task information related to the release
 
