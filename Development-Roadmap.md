_This is not an official roadmap at this point, but some informal ideas for improvements that could be developed in 2015. Selection of features to implement will be based on input from the SEED user community, and the interest of the developer community in contributing patches that implement some of these features._

### Integration with Federal software tools
* Asset Score connection
  * Add a “get asset score data” button that would call the DOE Asset Score APIs and pull asset data into SEED.
  * This would include both residences (Home Energy Score) and commercial (Commercial Building Asset Score).
  * A more advanced use case is to import audit data into SEED (from a stand-alone audit tool), then send it to Asset Score through those tools' APIs and get a score back.
* Portfolio Manager Integration
  * Automatically connect to PM API to get data updates

### Program Features
* Filtering
  * Need the standard set of query/filter options that most db’s have
    * Blank fields
    * wildcards -- SE*loop
* Mapping
  * Customization of fields to map on
    * Bring this into the UI, maybe in an admin role (an owner of an organization) to allow the owner to set the BEDES fields that they want to display in the mapping step, and to add their own fields to display in the mapping step.
* Matching
  * Add ability for user to select what field to match on
    * Right now the program always matches on Address and IDs
* Building data
  * Add feature to allow user to select which data file (when there are multiple data files associated with a building record) populates the master record. 
    * Right now it is the first file, so if you load 2013 and 2014 PM data in that order, the master record will show 2013. 
    * User should have control over this. 
* Data cleansing
  * Implement LBNL code for data cleansing from Building Performance Database
* Basic reporting features
  * Basic diagnostic information about buildings -- outliers, incompatible values between data fields, etc.
  * Calculate EUI, record by record, plus for whole database
  * Summary statistics -- floor area, 
* Dashboard
  * Buildings for your org
  * Possibly workflow related to a user’s role in the organization (e.g., “assign” buildings to a user for cleaning, follow-up, etc.)

### Installation, Configuration, and Operation
* Streamlined installation instructions / scripts for AWS installations
* Package SEED installation as an Amazon Machine Image, a Docker container, or some other sort of “packaged” distribution that can be easily installed
* Modify configuration and instructions to install SEED on a local (non-AWS) server
* Expand database beyond just PostgreSQL so users can host locally using whatever RDBMS is their standard -- survey city IT depts and find out what ones
* Get SEED, and all its dependencies, to run on a Windows platform; test and document.

### Admin features
* Save list of organizations and their associated users (with first name, last name and email) to a CSV file 
* When showing list of users associated with an organization, show the permissions (owner, member, viewer)
* Add view of date of creation to organization and user accounts
* Need SEED Setup functionality that allows the Admin to set up the the fields for a specific organization -- right now the fields are from the PM data that was automapped. Probably a big departure from the way the program works now -- there is a static list of fields, that are always displayed in the Building List Settings and the Detailed view. 
* Allow control over what fields are displayed in the Building List View / List Settings -- right now there are a bunch of fields in there that may be of less interest.
* Allow control over what fields appear in the Building List Detail View -- again there are a  lot of fields that the user may never use. 
* Allow control over what fields appear in the mapping list -- there is no need to have a giant list of options if they are never used for a specific implementation.
* The Admin could bring in a sample of all the known datasets, map them, and let SEED add the new field names, etc. Then from that list, the Admin could eliminate the unwanted fields. 