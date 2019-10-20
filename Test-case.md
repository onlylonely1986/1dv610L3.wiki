# Test cases

## Test case 1 - new scribble
**precondition**: login with: username:Admin password:Password 

**postcondition**: new scribble post on page

1. Write "Hello" in first box after "Say:".
2. Write "Good day" in second box after "Say more:".
3. Hit enter.
4. Se the new post show up on page. Se that only Admin's scribbles has a remove button after.


## Test case 1.2 - hit enter after posting a scribble
**precondition**: test case 1

**postcondition**: nothing should happend

1. Hit enter again after posting a scribble.
2. System should do nothing.

## Problem
2.1 System publish the last post again, as a new one. 

## Test case 1.3 - new scribble with different user
**precondition**: login with: username:katt password:1234567

**postcondition**: new scribble post on page with another user

1. Write "ok" in first box.
2. Write "good" in second box.
3. Hit enter.
4. Se the new post show up on page. Se that only katt's scribbles has a remove button after.


## Test case 2 - remove scribble post
**precondition**: use case 1.2

1. Remove katt's post, hit the button Remove efter the scribble-post.
2. Se the post disappear.
3. Reload.
4. Se it is still not there.

## Problem
2.1 The post is not disappear as it should.
