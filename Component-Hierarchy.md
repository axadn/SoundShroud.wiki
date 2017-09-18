## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * Upload Progress
    * Main Content
    * Song Progress

## NavBar
  * Nav Links
  * Search Field
  * Components: 
    * SessionButtonsContainer + SessionButtons
      * state: _session_

## Upload Progress
  * UploadProgressContainer + UploadProgress
    * state: _upload_

## Track Progress
  * SongProgressContainer + SongProgress
    * state: _current_track_
### **Note** : All other components are nested within Main Content

## Session
  * SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * state: _errors.session_

## Track Show
  * SongShowContainer + SongShow
    * Route: /#/tracks/:id
    * state: _tracks_
    * Components: 
      * CommentsContainer + Comments
        * state: _comments_

## User Show
  * UserShowContainer + UserShow
    * Route: /#/users/:id
    * state: _users_
    * Components:
        * SongsIndexContainer + SongsIndex
          * state: _tracks_ 

## Track Upload
  * UploadContainer + Upload
    * Route:/#/upload
    * state: _upload_
## Search Results
  * SearchResultsContainer + SearchResults
    * Route: /#/search_results
    * state: _tracks_, _users_, _search_results_

## Charts
  * ChartsContainer + Charts
    * Route: /#/charts
    * state: _tracks_, _charts_results_ids_
    