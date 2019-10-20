# Use cases

## Use case 1 - new scribble
**precondition**: login with: username:Admin password:Password 

**postcondition**: new scribble post on page

1. User give text input in both fields ['hej'] and ['good day'].
2. User hit enter.
4. System show up the new post on page with remove button after it.


## Use case 1.2 - new scribble with wrong input
**precondition**: use case 1

**postcondition**: System should answer with message about unvalid input.

1. User give [<script>window.alert("sometext");</script>] and ['Try'].
2. User hit enter.
4. System show up message: "You are not allowed to publish that kind of characters!".


## Use case 2 - remove scribble post
**precondition**: use case 1

1. User hit the remove button.
2. System let the post disappear.
