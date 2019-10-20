# Test cases

Here I have made some testcases to follow and se the results. As the tablet shows there are some unsolved cases yet and there is probably more to find if you search deeper.

|TEST ID|Description|Result|
|---|---|---|
|1|Add new scribble|1/OK|
|1.2|Add invalid scribble|1/OK|
|1.3|Add new scribble, different user|1/OK|
|1.4|Hit enter after posting a scribble|0|
|2|Remove scribble|0|
|||3/OK|

## Test case 1 - new scribble
**precondition**: login with: username:Admin password:Password 

**postcondition**: new scribble post on page

1. Write "Hello" in first box after "Say:".
2. Write "Good day" in second box after "Say more:".
3. Hit enter.

**Expected:**

Se the new post show up on page. Se that only Admin's scribbles has a remove button after.

## Test case 1.2 - test invalid characters
**precondition**: testcase 1.3

**postcondition**: new scribble post on page with another user

1. User give [<script>window.alert("sometext");</script>] and ['Try'].
2. User hit enter.

**Expected:** System show up message: "You are not allowed to publish that kind of characters!" and publish the scribble-item without tags.


## Test case 1.3 - new scribble with different user
**precondition**: login with: username:katt password:1234567

**postcondition**: new scribble post on page with another user

1. Write "ok" in first box.
2. Write "good" in second box.
3. Hit enter.

**Expected:** Se the new post show up on page. Se that only katt's scribbles has a remove button after.


## Test case 1.4 - hit enter after posting a scribble
**precondition**: test case 1

**postcondition**: nothing should happend

1. Hit enter again after posting a scribble.


**Expected:** System should do nothing.

**Problem**: System publish the last post again, as a new one. 


## Test case 2 - remove scribble post
**precondition**: use case 1.2

1. Remove katt's post, hit the button Remove efter the scribble-post.

**Expected:** The the post disappear.

**Problem**: The post is not disappear as it should.
