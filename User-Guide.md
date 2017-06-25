This section explains the User workflows in the website. This section will be useful to regular ns-3 users or developers or maintainers who interact with the website. The web application is currently deployed at [ns-apps.ee.washington.edu](ns-apps.ee.washington.edu). The complete workflows are explained with screenshots [here](https://docs.google.com/document/d/1xm_El6pD_cCaK63giHa6eQINYAErV0Wm9d7bcqcNVeg/edit?usp=sharing).

### ns-3 User
ns-3 Users are the primary target audience of this App Store. Users will be able to search for different Apps/Modules available in ns-3, visit the individual App pages and download them.

* Users will be able to search for an App from the search bar located in the navbar of the website.   

[[https://github.com/abhijithanilkumar/Images-ns3-AppStore/blob/master/search.png]]   

* Users can search for Apps based on Category, Author, Title, Abstract, and Description.   
 
[[https://github.com/abhijithanilkumar/Images-ns3-AppStore/blob/master/searchresults.png]]

* The search results can be sorted based on Downloads, Release Date, Name and Votes.

[[https://github.com/abhijithanilkumar/Images-ns3-AppStore/blob/master/tagsearch.png]]

* Users can download the App from the App Page which displays the App Details including Release History.

[[https://github.com/abhijithanilkumar/Images-ns3-AppStore/blob/master/apppage.png]]

### AppStore Maintainer
AppStore Maintainers will manage the AppStore by adding/editing data in the Store. Maintainers will be `Django Staff` users and will have access to edit all the apps in the store. 

* Maintainers create the page for a newly accepted App and assigns editors to it.

[[https://github.com/abhijithanilkumar/Images-ns3-AppStore/blob/master/superuser.png]]

* They can edit any App if the data is found to be misleading.

* Maintainer with superuser previleges will be adding data into the backend using the `Django Administration Panel`. This include new ns-3 releases, new tags, etc.

### ns-3 Developer
The Developers who create new Apps can use the webapp to publish their work and let users download it easily. An App can be added to the App Store once it is accepted by ns-3 maintainers.

* Once the Developer is made the editor of an App Page, he can edit the entire App Page to suit his requirements.   

* The Developer can Add or Edit Releases, and Authors.    

[[https://github.com/abhijithanilkumar/Images-ns3-AppStore/blob/master/editor.png]]

* The website is designed in such a way that the Apps are editable only by editors assigned by the maintainers.