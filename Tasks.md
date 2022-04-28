Every story has a set of tasks. Each task can be assigned to the user on the project.

# Creating tasks

Tasks can be created on the stories that belong to an active sprint. To do that, go to the details of the story that belongs to an active sprint.

<img height="500" alt="Screenshot 2022-03-24 at 18 42 43" src="https://user-images.githubusercontent.com/5161200/159977723-69e8f9f1-51a1-43bc-b4d4-90c9764592e8.png">

If the story does not belong to an active sprint, the tasks can not be created. In this case you will se the following message

<img height="500" alt="Screenshot 2022-03-24 at 18 43 54" src="https://user-images.githubusercontent.com/5161200/159977934-93282bc2-6848-47f2-b78b-024f28bee02c.png">

To create a new task click the **ADD TASK** button. A modal in which the tasks details should be inputed is shown.

<img width="399" alt="Screenshot 2022-03-24 at 18 45 39" src="https://user-images.githubusercontent.com/5161200/159978213-09abef98-17da-4bd7-a1c2-4f7500f95a9d.png">

Task has the following fields:
- **Description**: The description of the task
- **Time estimation**: Number of hours the task is estimated at
- **User**: Assigned user. By assigning the user during the creation of the task, user does not yet accept the task. You can read more about the acceptance of the tasks [here](#accepting-tasks).

# Editing and deleting tasks

Tasks can be edited if the story belongs to an active sprint. To edit the task, open the story details and click the pencil button.

<img width="562" alt="Screenshot 2022-03-24 at 18 49 56" src="https://user-images.githubusercontent.com/5161200/159978910-cc671afb-ca78-4c4d-bf0a-2f470ebfd00f.png">

A modal similar to the one for task creation will open where you can edit the task.

A task can always be deleted by clicking the trash can button.

# Accepting & rejecting tasks

Tasks assigned to the current user can be accepted by them. To do that, click the **ACCEPT** button.

<img width="562" alt="Screenshot 2022-03-24 at 18 53 14" src="https://user-images.githubusercontent.com/5161200/159979471-d2d33ec9-8f0b-4518-822e-354fb796a128.png">

After the task is accepted, a different user can not be assigned to it. A user that has accepted the task can also decline it.
To do that, click the **DECLINE** button.

<img width="558" alt="Screenshot 2022-03-24 at 18 54 34" src="https://user-images.githubusercontent.com/5161200/159979725-41ce38e4-2490-4349-bb35-c7cbb40cf5f8.png">

If the task is accepted, a checkmark is displayed to other users. This lets the users know, which user has accepted the task.

<img width="564" alt="Screenshot 2022-03-24 at 18 56 43" src="https://user-images.githubusercontent.com/5161200/159980127-ec5e30e9-fa95-4435-af55-8206d36274a0.png">

Accepted task can be rejected by clicking **REJECT** button which replaces **ACCEPT** button when task is accepted.
After task was rejected, whole process can repeat. New user can be assigned to this task and new user needs to accept the task to work on it.

# Tracking time spent on task

To track time you spent working on a single task, you first need to accept working on the task. When accepted, you will see new additional 'start' button on a task. When clicked, this button will start timing the time, spent on this task.

<img width="1153" alt="Screenshot 2022-04-28 at 21 31 22" src="https://user-images.githubusercontent.com/10084453/165831356-1001155f-f154-47d3-b7a3-dc8e7870bd23.png">

You can stop tracking the time spent by clicking 'stop' button. To view total time spend on task each day by each user, click 'clock' icon. A new dialog is opened.

<img width="615" alt="Screenshot 2022-04-28 at 21 35 34" src="https://user-images.githubusercontent.com/10084453/165831943-a2db75a7-4f9a-47df-95a1-4d0123f91ea3.png">

Here, you can not only see time spent on this task each day, you can also edit spent time and estimating time remaining to finish the task.
After you finish working on a task, we suggest you to modify ``Remaining work'' field for according task, so updated user story estimate will be more accurate.

You can also see time spent working on this task by other users. You can edit time spent only for yourself.

# Finish working on a task

When all the work on a task is completed, please open work history menu for this task again (see above: menu can be opened by clicking on 'clock' icon). Here, you can click on `Finish Task` button. This can be done only by a person currently working on a task.

When clicked, task is marked as finished. When task is finished, its information cannot be modified and assigned person cannot track working time for this task. If requirements have slightly changed or a minor feature was forgotten, you can reopen a task by clicking `Start working on a task again button` in same dialog.

<img width="615" alt="Screenshot 2022-04-28 at 21 43 32" src="https://user-images.githubusercontent.com/10084453/165833146-5af74c03-3a19-413b-ad8f-cb4e3dea2d82.png">

When all task on a user story are finished, whole story can be accepted by product owner. See [user story documentation](https://github.com/smrpo-skupina9-2022/docs/wiki/Creating-and-managing-user-stories) for more information.

