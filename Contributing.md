# node-mongoose.js

[node-mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/node-mongoose.js) is a tern plugin which adds support for [Mongoose](http://mongoosejs.com/) to the JavaScript code intelligence system [Tern](http://ternjs.net/).
	
This plugin is generated, so if you wish to contribute it, don't update it at hand. This page explains the generation process of this plugin and how to contribute to this plugin to improve it.

# Generation process

Before explaining which file you must update it to contribute, let's see the generation process. Here a scheme which shows the generation process of the [node-mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/node-mongoose.js) tern plugin : 

![Generation process](images/GenerationProcess.png)

 (1). JavaScript sources files of [node-mongoose](https://github.com/mongodb/node-mongoose) are parsed with [dox](https://github.com/visionmedia/dox) to generate a `dox JSON Representation`. The result of the dox JSON representation is stored in the [generator/data/api.json](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/data/api.json) and [generator/data/api.json.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/data/api.json.js) (which is the same thing than `generator/data/api.json`, we will see what is the goal of this file in the next section). If you wish to regenerate those 2 files,   
 
  * edit [generator/data/node/js2api_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/data/node/js2api_mongoose.js)  with the path of the [node-mongoose](https://github.com/mongodb/node-mongoose) :
 
 	`var basedir = "D:/_Projects/git/node-mongoose/"`
 
  * launch the following command to generate `generator/data/api.json` :
  
	`node generator/data/node/js2api_mongoose`
 
 (2). the dox [generator/data/api.json](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/data/api.json) is transformed to a tern JSON type definition with the JavaScript utility : 
 
 	`var ternDef = dox2tern.Mongoose.generate(api);`
 	
This JavaScript comes from [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js) which is based on [generator/dox2tern.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern.js)

(3). the generated tern JSON type definition is merged with the template [generator/node/template.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/node/template.js) to generate the tern plugin  [node-mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/node-mongoose.js)

The steps (2) and (3) are done with the following command : 

	`node generator/node/make_plugin.js`
	
# how to contribute ?

The [dox](https://github.com/visionmedia/dox) project uses the comments of JavaScript files to generate a JSON representation of the sources files. But comments are sometimes limited and it misses some information. To fix this problem, [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js) help the generation process, in other words [generator/dox2tern.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern.js) transform the dox JSON representation to a tern JSON type definition and [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js) can override some information like `!type`, `!effects`.

Take a sample to understand how to contribute to [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js).

Here the following code (you can find the demo at [demos/mongoose_model.html](https://github.com/angelozerr/tern-node-mongoose/blob/master/demos/mongoose_model.html)) : 

````javascript
var mongoose = require('mongoose');

var Cat = mongoose.model('Cat', { name: String });

var kitty = new Cat({ name: 'Zildjian' });
kitty.save(function (err) {
  if (err) // ...
});
````

In this case, we expect :

 * having completion of model methods for kitty variable.
 
 ![Model save](images/CodeMirror_TernNodeMongooseModelSave.png)
 
 * having completion of Error methods for err callback variable :
 
 ![Error callback](images/CodeMirror_TernNodeMongooseErrCalback.png)
 
 Those 2 cases doesn't work, because :
 
  * Mongoose#model is not well commented.
  * callback function of model#save is not well commented (don't know the parameters of the callback). 

## dox2tern

To fix those 2 problems, you must override !type inside [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js). Before explaining how to fix those 2 problems, you must know how to transform dox to tern definition. You have 2 choices :

 * in dev mode, you can open the HTML page [generator/html/dox2tern.html](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/html/dox2tern.html) which transform the dox 
[generator/data/api.json.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/data/api.json.js) 
to tern definition. The cool thing is that you can set breakpoint inside [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js) or [generator/dox2tern.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern.js)
 * once you have updated [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js) you can generate the tern plugin with the following command : 

	`node generator/node/make_plugin.js`
	
and play with HTML demos [demos](https://github.com/angelozerr/tern-node-mongoose/blob/master/demos)
 
## Mongoose#model

JavaScript source of mongoose#model doesn't define @return model in their comment for Mongoose#model. The transformer [generator/dox2tern.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern.js) generate from api.json the following JSON type definition : 

````json
"Mongoose": {
  ....
  "model": {
    "!type": "fn(name: string, schema?: +schema.Schema, collection?: string, skipInit?: bool)"
  }
  ....  
}
````

You can see that model function doesn't return a model type. So tern cannot know that Cat is a model type (not an instance of model). To fix this problem we should write this JSON Type definition : 

````json
"Mongoose": {
  ....
  "model": {
    "!type": "fn(name: string, schema?: +schema.Schema, collection?: string, skipInit?: bool) -> model.model"
  }
  ....  
}
````

To manage that, we must override the model type inside the [generator/dox2tern_mongoose.js](https://github.com/angelozerr/tern-node-mongoose/blob/master/generator/dox2tern_mongoose.js) by adding an new rule inside getType function : 

````javascript
var getType = function(moduleName, className, methodName, staticMethod) {
    switch(className) {
    case 'Mongoose':
      if (!methodName) {
      }
      else {
        // type for Mongoose methods
        switch(methodName) {
        case 'model':
          return "fn(name: string, schema?: +schema.Schema, collection?: string, skipInit?: bool) -> model.Model";
        }
      }
      break; 
...
````

Now the completion works for kitty methods.

![Model save](images/CodeMirror_TernNodeMongooseModelSave.png)

## model#save

At this step, completion for err variable doesn't work. We must override mode#save with this JSON : 

````json
fn(fn?: fn(err: +Error, product: +model.Model, numberAffected: number))
````

like this : 

````javascript
var getType = function(moduleName, className, methodName, staticMethod) {
   ...     
    case 'Model':
      if (!methodName) {
      }
      else {
        // type for Model methods
        switch(methodName) {
        case 'save':
          return "fn(fn?: fn(err: +Error, product: +model.Model, numberAffected: number))";
      ...
        }
      }
      break;      
...
````

Completion works now : 

![Error callback](images/CodeMirror_TernNodeMongooseErrCalback.png)