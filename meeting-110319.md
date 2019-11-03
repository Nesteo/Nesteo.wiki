# NewNestingBox Workflow
* User enters all details
* special API endpoint for new nesting box
* ID optional
  * when no ID is entered, backend generates ID
  * if ID is entered (and textfield is leaved)
    * Request for box with this ID
      * if response empty OK
      * if response not empty give feedback
* dropdown menus for 
  * region
  * owner
  * species
* date picker
  * default "today"
* **New:**
  * Enter all data -> Send -> Get ID -> write ID on Box -> hang up -> take photo -> done
* **Existing:**
  * Enter all data -> Send -> Success -> maybe upload photo from gallery -> done

## Owner, Region...
* Known owners, regions.. trivial
* New Owners, regions ....
  * Send with null-id, backend will create new entry

# Inspections
* PUT/POST to /api/v1/nesting-boxes/{id}/inspections/
  * success -> upload photo

# Authentication
* Enter user data
* "Login"
* /api/v1/auth request -> if response makes sense, save info in keystore
