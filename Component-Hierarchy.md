> App
  * Session Page
    > header (logo, login form) [display: flex; justify-content: space-between]
      * __COMPONENT:__ login form (email, password, button)

    > main (product overview, signup form) [2 flexboxes]
      * __COMPONENT:__ signup form


  * Newsfeed/Posts Index
    > header
      * div (logo button)
      * nav
        > wall

        > newsfeed

        > friend requests icon (__COMPONENT:__ dropdown)
          * header
          * items
          * footer

    > __COMPONENT:__ main/posts list
      * __COMPONENT:__ post form (on click => modal/dimmed background)
        > profile pic

        > textbox

        > Post button

      * __COMPONENT:__ post items
        > header

        > main
          * text
          * picture
          * footer
            > Like

            > Comment

        > likes

        > __COMPONENT:__ comment form
          * profile pic
          * input box (press Enter to submit)


  * Wall
    > header {same as newsfeed}

    > __COMPONENT:__ top section
      * cover photo
      * profile pic [different styling; aside]
      * div
        > Friends button row [on other users' walls]

        > username

        > tabs row (Timeline, Friends & #)

    > aside
      * __COMPONENT:__ Friends box

    > main {same as newsfeed; user's posts & friends who posted to wall}