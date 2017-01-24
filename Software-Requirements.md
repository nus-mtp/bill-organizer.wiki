# The Goal of the Project

* Paperless filing of bills
* Provide insights from bills for personal financial management
* Automated bill categorization and organization

# Requirement Gathering 

* **Brainstormed** on our own, coming up with questions and have our own understanding of the project
* **Interviewed** prof to understand the problem better and discussing about the solution
* **Analyzed** competing products' UI

# Glossary


# Non-Functional Requirements

* The bill organizer must be robust, ie. it doesn’t have bugs that crash the whole system and ideally it doesn’t have bugs at all.  
Measurement: unit tests + integration tests
* The bill organizer must be intuitive to use and user-friendly.  
Measurement: usability tests?
* The bill organizer must uphold privacy so that only the authorized person can access his/her data
* The bill organizer must be secure so that it’s difficult to crack the system and extract valuable data.  
Measurement: penetration tests
* The bill organizer should be scalable -- can handle up to 10K users (for now?)
* Strong user password requirements (length, special characters etc)
* Inactivity timeouts ??
* The bill organizer should be efficient -- each of the page should load under 2000 ms? (https://developers.google.com/speed/docs/insights/Server says server response time should be under 200ms)
(https://developers.google.com/web/progressive-web-apps/ says 53% of users will abandon a site if it takes longer than 3 seconds to load!)
* In case of a system crash, there must be no data loss.
* The bill organizer must be compatible with major browsers (Chrome, Firefox, Opera, Safari, Edge, etc) and mobile browsers.
* The bill organizer must be able to handle documents of up to 50MB.

# Functional Requirements

### Authentication/Profile
* As a user, I want to be able to register into the system
* As a user, I want to be able to log in into the system
* As a user, I want my credentials to be remembered so that I don’t have to re-type them next time I visit the website on the same machine
* As a user, I want to have a mechanism to retrieve my password in case I forget it
* As a user, I want to edit my user information (e.g. display name, email address, password) after I have registered for an account.


### Bills organization
* As a user, I want to upload my scanned bills so that it can be organized in the system
* As a user, I want to view my bills in an organized way (in categories)
* As a user, I want to be able to customize (add, rename , remove) categories.
* As a user, I want to edit information for a specific bill after I have uploaded it in case the information is not captured properly.
* As a user, I want to delete bills that have been uploaded.
* As a user, I want the bills I uploaded to be renamed according to the date in the bill so that I can easily know which bills corresponds to which time period
* As a user, I want to download the bills I have uploaded so that I can access it from anywhere
* As a user, I want to be able to manually add bill information so that information is not lost if user do not have the bill/lost the bill.
* As a user, I want to search for specific bills using keywords so that I can find the information I need conveniently.
* As a user, I want to integrate the bill organizer with my choice of file hosting service so that it’s easier for me to access my files
* As a user, I want to access the bill organizer from my mobile (I can scan my bills directly instead of uploading)

### Statistics
* As a user, I want to view expenditure statistics in a particular time period (e.g. 1 month, 3 months, 6 months, 1 year).
* As a user, I want to view expenditure statistics in a graphical format (e.g. bar graph, pie chart) so that I can see how much I have spent easily.
* As a user, I want to be able to export my statistics data so that I feel safe that I would not lose them.
* As a user, I want to print my bill summary so that I can view them without internet connection
