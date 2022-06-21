## Frontend Rendering and Data Structure
This documentation aims to describe in detail what happens in the frontend, this is how data gets requested from the running backend, what checks it undergoes, how it is displayed to the user, and finally how it gets sent back to the backend, for instance for storing changes. This in done in hope of clarifying the code making up the page files of the frontend, while at the same time giving an understanding of the overall idea and paradigms that were followed during the project's development.

The core feature of the website is to let the user edit some form, and then upon saving the changes send this form, this is a data object representing it, to the backend to ultimately save it within a database. When the user enters the view for filling out a new form, the page first requires the backend to send it a predefined template, a data object that holds the default structure and contents, as well as the selectability and the type of fields to be displayed. This object, currently, originates from instantiating the class `ProjectReportTemplate`, which provides a field called `groups`. This variable is Map containing `Group` objects and Strings as keys to identify and access each group. A group in turn is itself a collection of fields, and a field is, from the frontend's perspective, ultimately an editable region in which a user can write text or select one of a given amount of options (among other kinds of fields).
The initially loaded form is therefor a template of groups, each containing several fields. How exactly these groups are initialized and assembled can be seen in the `DefaultProjectReportTemplate` class of the backend, which defines several groups and then assigns them to an initially instantiated `ProjectReportTemplate` object.

`erstellen.js` is the page rendered when a user wants to fill out a new form. The page first calls `getServerSideProps()` which sends a fetch request to the running backend to receive the data representing the default template. Next this obtained data object is passed to the function `HomePage()` which iterates through the data and displays to the user. While this function doesn't alter the template in any way, it's iteration loops provide a good entry point for understanding the object's structure. The specific call is `HomePage({allData})`, where `allData` is the template object. Below is the main code of the function.

![HomePage code](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/frontend/images/homeFunction.PNG)

The map()-function is equivalent to an iteration over the object it is called upon. Here the call is `groups.map()`, where `groups` is an array. The map()-function iterates over all the array's values and alters them according to the given function parameter (`map(function)`, for further understanding you may refer to the JavaScript reference). After iterating, map() returns a new array with the modified values, however leaving `groups` unchanged. `groups` itself is a property of `allData` and contains, as the name suggests, the data of a single group (fields and further attributes such as identifiers and flags). Right after it another iteration occurs, this time within a single group object, here named `dataOut`. Within this block several data gets extracted from `dataOut` which is used to assemble HTML-elements which ultimately make up the new form the user can edit. The picture below shows conceptually a full expansion of `allData`.

![allData data structuring](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/frontend/images/allData.PNG)

In summary, a form consists of many groups, each of which consists of individual attributes and many fields, each of which consist of a number of indiv. attributes. Following a short overview about a field-object will be given, such to clarify the meaning of each property and how it is used.

- `number`: a label of the field specifying its position and category (or subcategory) within the list of fields of the group. Ex.: "0", "1.a", "1.b"<br/>
- `name`: like `number`, serves as a descriptor of the field<br/>
- `inputType`: a string specifying the type of the field. There are a total of 4 different types being: 'SINGLE_INPUT', 'MULTI_INPUT', 'SELECT_SINGLE_INPUT' and 'SELECT_MULTI_INPUT'. The `HomePage()`-function selects and sets the corresponding HTML-field based on this attribute<br/>
- `type`: specifies the input type of the data the field holds. Could be for ex. an integer, a string or a date<br/>
- `value`: the value contained in the field (for 'SINGLE'-input-type fields)<br/>
- `values`: an amount of values contained in the field (for 'MULTI'-input-type fields)<br/>
- `allowedValues`: the field may only accept one the specified values (for instance given on 'SELECTION'-fields)<br/>
- `modifiers`: holds META-information about the field, such as whether the field is required to be filled (to hold data) or not. Values include: "REQUIRED" and "AUTOGENERATED"<br/>

Each of these attributes is also carried over to the backend, where dedicated classes then access them to finally map the entire object to a DB-entry.
In assembling HTML-SpecificComponent (this is the field) in `HomePage()`, one can notice there are calls such as `OptionDecide()`, `DisDecide()` (for "disable") and `LabDecide()` for how to display the field's label. Each of these function's accepts as a parameter a filed object. Then by reading the `modifiers` attribute the method decides for ex. whether the field is a "REQUIRED" field or not, based on which the field is then marked as such.

Potential improvements.
passing data to backend (ProjectReportSBMapper)
fillUp: new/modified inputs
Optimization: no more 'value' attr; only submit change inst. of entire form; client-side caching?

## Form Submission to Backend
After `HomePage()` is run, the user can interact with the displayed field, this is edit them. After filling up the form, the user clicks on the Speichern-(Save)-button, which triggers a call of `fillUp()`.