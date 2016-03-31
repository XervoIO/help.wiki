# LISTEN ON THE PORT ENVIRONMENT VARIABLE

All apps should be configured to listen on the port provided in the PORT environment variable (process.env.PORT). This variable will always hold the port available inside your servo that allows your application to be accessible within the Modulus infrastructure. your application. The Modulus routing system will handle directing requests from the internet to your application and vice-versa.

    var http = require('http');

    http.createServer(function (req, res) {
      res.writeHead(200, {'Content-Type': 'text/plain'});
      res.end('Hello World\n');
    }).listen(process.env.PORT);
    
    console.log('Server running on port ' + process.env.PORT);

You can also provide a "default port" for local testing using the || JavaScript operator. The code below will use the environment variable if present, or 9999 otherwise.

    var port = process.env.PORT || 9999;

# INCLUDE YOUR MODULES IN THE PACKAGE.JSON FILE

Any dependencies you have must be placed inside your package.json. You can manually set your dependencies, or you can use --save when you npm install.

Note: Only the dependencies will be installed. Any other dependencies section, such as devDependencies, will not be installed.

Note: It is highly recommended that you always provide a version for your dependencies, and avoid using "*" for the version. This ensures your application will always get the right versions of the modules you specify. Using `--save` will always save a version range and is the best way to ensure your dependencies stay the same.

    {
      "name" : "MyApplication",
      "version" : "0.0.1",
      "dependencies" : {
        "express" : "3.x",
        "someOtherModule" : "0.1.0"
      }
    }

# SPECIFY THE MAIN APPLICATION FILE

By default Modulus will look for an app.js file to run. If your main application file is named differently, you must specify the main file in the package.json file.

    {
      "name" : "MyApplication",
      "version" : "0.0.1",
      "main": "../path/to/main_app_file.js"
      "dependencies" : {
        "express" : "3.x"
      }
    }

# SET THE NODE VERSION

It is important that you specify which version of Node your project requires so Modulus knows what to install. By default the latest stable release is used, however, sometimes that is not what you want.

Add an engines property to your package.json file, listing which version of Node Modulus should install use in your servos.

    {
      "name" : "MyApplication",
      "version" : "0.0.1",
      "main": "../path/to/main_app_file.js"
      "dependencies" : {
        "express" : "3.x"
      },
      "engines" : {
        "node": "0.8.x"
      } 
    }
