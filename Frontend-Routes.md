# User-facing routes

## /signup
### Sign up page
This page displays a signup form.
* Note: Will replace this with a modal 

* GET /signup
* POST /signup

## /
### This is the splash / page.
For now this will just be a nice looking page with info on events & the site or whatever. Maybe show categories of events here 

* GET /

## /events
### This page will display different events going on.

* GET /events (get list of events) 
* POST /events (create a new event)

## /events/:id
### Show a specific event

* GET /events/:id (load page) 
* PUT /events/:id (edit event info) - user who made event only
* DELETE /events/:id (delete event) - user who made event only
