The components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `UserForm`
* `/boards`
  * `BoardIndex`
    * `BoardIndexItem`
* `/board/:boardId`
  * `ListIndex`
    * `ListIndexItem`
      * `CardIndex`
* `/board/:boardId/:cardId`
  * `CardIndexItem`
* `/users/:userId`
  * `ProfileComponent`
