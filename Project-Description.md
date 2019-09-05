# **Project Description - Nesteo**

## **a) Project Name: Nesteo**

Team (German students):
*   Simon Oyen
*   Marcus Wichelmann
*   Simon Schwierzeck

## **b) What is it: brief, clear and simple**

**Nesteo** is a (web-)app for bird ringing/bird banding associations which can be used for localization, management and visualization of scientific data regarding nesting boxes.

## **c) What problem does it solve**

Keeping track of large numbers of nesting boxes with something like excel-sheets is
*   not user-friendly
*   prone to inconsistency
*   confusing
*   not scalable

With a web-app specifically designed for that purpose, collecting, managing and visualizing data can be made
*   more intuitive
*   easier to maintain
*   usable on every device

## **d) Who does it serve**

This product is designed for bird ringing/bird banding associations, which are collecting a lot of scientific data about birds and their nesting boxes. Nevertheless it can easily be altered to fit other purposes, i.E. for beekeepers to keep track of their beehives.

Even though the resulting product is intended to be universally usable by any ringing association and potentially released as open source software, we are in contact with a ringing association in Vechta (Lower Saxony, Germany) which requested such a platform and plans to make use of it in the future. They already have a large database (excel-sheets) with over 5 years of ringing data and many nesting boxes. Building an import tool for this (unfortunately very inconsistent) data could be made part of this project.

## **e) Who are your potential competitors and how will your product be differentiated**

Mainly this product will act as a replacement for currently used excel-sheets to solve the above-mentioned deficiencies. There are other platforms on the web for keeping track of bird rings or collecting the results of looking into naturally built bird nests, but we don't know any who answer the purpose of managing data about the hanging and yearly inspection of nesting boxes.

## **Usage scenarios**

Here are the most important features the app should provide:

### **Authentication**

The user should authenticate himself once at app installation. This ensures data safety and allows the software to automatically keep track of which user has hung up a nesting box or done an inspection.

### **Entering newly hung up nesting boxes**

1. The user hangs up a nesting box
2. The app displays an ID that the user has to write onto the box
3. The user enters some more details on the nesting box like the material, hole size and owner
4. The user submits the form, the nesting box is automatically positioned (using GPS) and saved

### **Doing a yearly inspection**

1. The user inspects the nesting box and potentially rings some birds
2. The app automatically displays nearby nesting boxes and the user can select one
3. The user enters some inspection data: Has the box been cleaned? How many eggs and birds are in it? How old are they? How many of them have been ringed? Species? Gender?
4. The user submits the form, the inspection data is saved

### **Data visualization**

The app could display a map with all the nesting boxes and could indicate using colourful markers whether the box has been checked this year. This helps the user to find nesting boxes and prevents him from forgetting inspections.

Furthermore the app could show some diagrams that provide the user with informative statistics like the "success rate" per location, bird or year.

## **Difficulties and scope**

*   Problems
    *   Nesting boxes often are in regions without internet-access
    *   In case that multiple people are hanging nesting boxes independently at the same time, there needs to be some kind of mechanmism to prevent ID conflicts
*   Scope
    *   Frontend should be an app (Flutter/Dart) or webapp (Vue.js, Bootstrap)
        *   Offline usage and synchronization
    *   Backend
        *   Database: MariaDB
        *   Server with ASP.NET Core
            *   Entity Framework Core for database communication
