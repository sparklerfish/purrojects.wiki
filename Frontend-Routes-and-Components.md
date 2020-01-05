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
    * `CommentForm`
    * `CommentIndex`
        * `CommentIndexItem`
    * `CommentNewForm`
* `/projects/:projects/new`
    * `ProjectNewForm`
* `/projects/:projects/edit`
    * `ProjectEditForm`