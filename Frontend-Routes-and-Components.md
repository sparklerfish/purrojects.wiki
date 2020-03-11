# Frontend Routes and Components

The component hierarchy is as follows:

* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `footer`


Routes to render components between `nav` and `footer`:

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/projects`
    * `ProjectIndex`
* `/projects/:projectId`
    * `ProjectShow`
        * `StepIndex`
            * `StepIndexItem`
    * `CommentIndex`
        * `CommentIndexItem`
    * `CommentNewForm`
* `/projects/new`
    * `ProjectNewForm`
* `/projects/create`
    * `NewProjectIndex`
* `/projects/:projectId/update`
    * `EditProjectIndex`
* `/steps/:stepId/edit`
    * `StepEditForm`
* `/steps/:projectId/edit`
    * `ProjectEditForm`
* `/projects/search/:query`
    * `ProjectIndex`
