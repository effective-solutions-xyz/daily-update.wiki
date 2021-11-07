# Main components
* Task
* Sub Task
* State
* Feature/Issue
* Project
* Project Type
* Workplace
* Daily Update
* Grant Chart
* Planning
* Release

## Task
**Task** is the most important part of the system. We expect most users will directly interact with that tasks and most of the others will be generated based on content in tasks and actions performed on those tasks
* A task can be assigned to only one at any given moment. 
* Assigned can be changed while the task is moving from state to state
* But for a given task only one assigned will be considered for reporting purposes
* Task can have a set of collaborators. 

## Sub Task
A task can have multiple sub-tasks.
* Subtasks can be used to break down the main task.
* But it does not contain a start date and, end date or any status
* Can't assign sub-tasks to another user. 

## State
* States are defined for each project separately
* But it must have a `COMPLETE` state. With is the last state of the task journey. Once the task is completed it needs to be moved to the `COMPLET` status
* User can sort state priority accordingly. and add or remove tasks later as required
* But there may be required specific status based on the **project type**
* Following parameters are configured for a task related to a given state
   * Planned start date
   * Planned end date
   * Started date time
   * End date time
   * Assign to

## Feature/Issue
* This is not required
* But if there are multiple tasks that need to be created ( when there are multiple direct contributors ) to achieve a feature, a feature can be created to group a set of tasks
* Feature does not have a separate timeline. Timeline for the feature will be derived based on the timeline for related tasks
 
## Project
* Task status will be defined for a project
* And relevant users need to be tagged for a project

## Project Type
* Project type is used to feature customization
* There can be a predefined set of statuses based on the project time
* Some of them may be required

