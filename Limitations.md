Currently, the following features are in need of implementation:

Search through reminder list 
1. We will query the database to find the array using Mongoose.
2. After that we'd parse through the array to find the keywords based on the input.
3. The request will be sent to another route.

Generate tags for reminders
1. We will go into list.ejs and add a div tag to each reminder 
2. Use ejs to embed the tag name into each <li> within the sub-list's description
3. Using a span tag, we will implement an icon to delete the tag which will remove it from the array.

Import File
1. Using the same logic as our Export button in reverse, we will JSON.parse(string). The string will be from an .txt file. 
2. After parsing, we will insert it into the Mongo DB database using Mongoose (.save)

Custom Weather Location
1. At the moment, all sub-task's weather is based on the user's first reminder location.
2. We will store the data into each reminder object through Mongoose.
3. Every time the page is opened, the Dark Sky API data will be queried and sent to each object.

Edit Button
1. We need an edit button which retrieves user's data using Mongoose database
2. Insert custom reminder data into an edit reminder modal
3. Each input would have the existing data which the user will be able to edit.
4. Upon submission of the edit, the values are saved using Mongoose database.