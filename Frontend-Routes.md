The components are organized as follows:

* `Root`
    * `App`
        * `NavBar`
        * `SideBar`
        * `ViewPort`
        * `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/`
    * `Splash`
* `/login`
    * `Session Form`
* `/signIn`
    * `Session Form`
* `/client/:channelId`
    * `Messages Container`
        * `Messages`