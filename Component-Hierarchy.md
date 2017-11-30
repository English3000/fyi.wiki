> App
  * Gateway Page
    > header (logo) [display: flex; justify-content: space-between]
      * __COMPONENT:__ Gateway Form (button, email, password, button)

    > main (product overview) [2 flexboxes]; Demo Button __COMPONENT__

  * Newsfeed/Posts Index Page
    > header (logo button)
      * nav
        > profile pic + current user's name (links to their User Show Page)

        > home (links to this page)

        > friend requests icon (dropdown) + # of outstanding friend requests
          * list of Friend Request Items __COMPONENT__

        > logout icon

    > __COMPONENT:__ main/Posts Index
      * __COMPONENT:__ Post Form
        > profile pic

        > textbox

        > privacy settings

        > Post button

      * __COMPONENT:__ Post Index Items
        > header

        > main
          * profile pic + poster's name
          * body
          * delete button (on hover)
            > like button + # of likes

            > __COMPONENT:__ Comments

            > __COMPONENT:__ Comment Form
              * profile pic
              * input box
              * post button

  * Wall
    > header {same as newsfeed}

    > __COMPONENT:__ User Profile
      * cover photo (click to upload new photo)
      * profile pic (click to upload new photo)
      * username (& Friend button/# of friends [for current user])

    > aside
      * __COMPONENT:__ Friends box

    > main {same as newsfeed, except only current user's posts}