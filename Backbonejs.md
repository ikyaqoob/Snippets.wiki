## Backbone 6 Components 
* Models = store data
* Views = displays **model data** on web page
* Collections = (JS array of models)
* Events =  bind custom events to code
* Routers = using anchor tag to navigate to apps parts
* Sync   =maps backbone data to the server side

Backbone Components are JS objects with JS Methods and properties as key value pairs
Frameworks need configuration
Backbone is Library => prebuilt functions
B is highly customizable
Breaking code in to modules 
Data Modelling => DB dev storing data in to the DB


//Name Spacing 
Var app = app || {} ;

app.SingleDataModel = Backbone.Model.extend({
});
// default properties of the object 
app.SingleDataModel = Backbone.Model.extend({
defaults:{
defvar1:"default value",
defvar2 :3,
}
)};

var instanceOfSingleDataModel = new app.SingleDataModel({objkey:objvalue anotherobjkey:anotherobjvalue});
//to get the object of properties as JSON
instanceofSingleDataModel.toJSON();



