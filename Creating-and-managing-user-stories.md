This page tells you how to add new user stories to the project and how to manage existing stories in projects. Only product owner and methodology admin can create new stories or update existing one, so make sure your project role allows you to do so.

## Creating stories

Use side menu to navigate to [projects](https://smrpo.shrek.si/projects).

<img width="305" alt="Screenshot 2022-03-22 at 20 28 29" src="https://user-images.githubusercontent.com/10084453/159560389-fadd738e-7292-4295-b7fe-30057b65b794.png">

On this page, you can see all existing projects. Since stories are bound to projects and sprints inside the project, select a project for which you want to see and manage user stories.
Once you have selected and opened a project, all existing user stories for the project will be listed in the section **Project backlog**.
If there are no stories, you should see something like this:

![image](https://user-images.githubusercontent.com/32847450/159957940-c8d504dd-19d1-4c71-9a63-8ee21cd84b41.png)

To add new user story, simply click the button **ADD STORY**. New dialog window should open shortly after:

![image](https://user-images.githubusercontent.com/32847450/159959209-7cad450f-f5fc-4f0d-ac9c-9e7920719d82.png)

You must choose the priority from a drop-down menu, business value from 1-10 (help yourself with the arrows inside the input field) and the time estimate needed to complete this user story. Time estimate in this field is expressed in "points" where 1 point equals to roughly 6 hours. **Only methodology admin can set the time estimate!** and the field can be left empty in this case, or if you decide to input it later on.
Then enter the user story name and its description, both are mandatory.
If you wish to add acceptance tests needed to complete the story, you can do this now, or you can add them after but **before the story enters an active sprint**! To add an acceptance test, type a name that briefly describes the test into the input with the placeholder _New test_ and click **ADD**. You can remove the test before submitting, or you can do it later before the story enter an active sprint.

![image](https://user-images.githubusercontent.com/32847450/159961534-006a73a5-7681-4d4d-996a-9f3385d73745.png)

Once you are happy with the inputted information, click the button **CREATE** to publish the user story into the product backlog.
You should now see your newly created user story at the bottom (Under existing stories that are parts of active sprints)

![image](https://user-images.githubusercontent.com/32847450/159962329-939d27ab-50fc-487b-aafa-0c0359987ece.png)

Cards in the product backlog will show general information about the user stories. Stories that are part of active sprints will be shown in the left column(TO DO) and will have blue headers, new stories will have grey headers. Completed user stories will be shown in the right column(DONE).
If you wish to see details of a story or **edit** it click on the button **VIEW DETAILS**. A new modal window should open:

![image](https://user-images.githubusercontent.com/32847450/159963566-cc9dbcf5-d31f-47dd-98ec-adf1b9d908b6.png)

Everyone can view the story details, but only product owner and methodology admin can edit its information(time estimate is restricted to methodology admin) or delete the user story which isn't part of an active sprint or isn't already completed. After you are happy with the updated user story details, click the button **SAVE CHANGES** at the bottom of the dialog window to update the story. This button will only show up if there were changes made to the story and by failing to save them you will lose all the updated information.

![image](https://user-images.githubusercontent.com/32847450/159966293-55e32a24-e419-45cf-8d6b-3d0c3dfd185f.png)

## Accepting & Rejecting User Stories

At the end of a sprint, user stories from active sprint can be confirmed or rejected by product owner.

- Stories can be rejected at any time during active sprint
- Stories can be accepted when all story tasks are completed (Note: if story doesn't have any tasks, it **cannot** be completed).

Product owner can accept or reject user story at the bottom of a story card:

<img width="483" alt="Screenshot 2022-04-28 at 19 32 36" src="https://user-images.githubusercontent.com/10084453/165813097-39243f97-c136-4c0a-9aa8-02a7a36e7492.png">

## Commenting on stories

All team members on a project can add comments to created user stories. To add a comment, simply open a story card and post your comment.

<img width="483" alt="Screenshot 2022-04-28 at 19 37 45" src="https://user-images.githubusercontent.com/10084453/165813923-1de45165-7c9c-4f44-bfb8-352354ddb556.png">

