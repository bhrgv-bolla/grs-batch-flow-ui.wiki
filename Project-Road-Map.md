Welcome to the grs-batch-flow-ui wiki!

# Status

***

### MVP 1 ( Delayed )

Use the D3 V4 ( Latest version since it got more )
At Least 10 jobs as nodes

And all the dependencies b/w those links

***

### MVP 2

Persistence of these nodes and links.

Rest service to 
* Add a job ( done )
* Add a link (done)
* Get the json of links and nodes (done )
* **Modify a job. Add additional attributes to the jobs. Update additional attributes attribute.**

***

### MVP 3 ( Completed )

Write React Component 
* Pulls data by a call to the rest service from MVP2
* Uses the data whatever it is and renders it on to the screen using d3 ( ReactJS + D3 approach #3 ) Let D3 take care of React's DOM manipulation

***

### MVP 4

User functionality
* Check for an awesome form component following material UI principles for React
* Start writing forms for all the different permutations of end points
       1. one form for adding a job
       2. one form for adding a link
       3. one form for searching for a job
       4. one form for filtering
* forms should be declarative => Take a mongo schema definition and build a form from it. 


## Release 1 ( By January 15th, 2017 )

Should have 
* way to add jobs and links.
* way to filter jobs based on tags.
* way to see more information about a job and a link on click.

## Release 2 ( By January 30th, 2017 )

Should have
* way to identify a user ( SSO authentication ).
* funny stats on contributions.