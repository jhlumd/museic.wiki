Our components are organized as follows:
* `Root`
    * `App`
        * `Header`
        * `NavBar`
            * `BreadCrumbs`
            * `FlyoutMenu`
        * (main component goes here)
        * `Footer`
* The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/snippets`
    * `snippetIndex`
        * `snippetTitleBar`
        * `snippetCard`
* `/snippets/:snippetId`
    * `snippetShow`
        * `Comments`
        * `SnippetSuggestions`
* `/user/:username`
    * `UserShow`
        * `SnippetIndex`
        * `FanIndex`