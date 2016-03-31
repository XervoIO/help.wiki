All Modulus projects have the option to specify any version of Node.js or io.js. This includes both stable and unstable releases. Modulus makes use of the package.json engines field for controlling the version at both build and run time.

#### By default all projects use the latest stable version Node.js (5.x.x).

To specify a version for your project, you need to define a "node" or "iojs" engine version in your package.json, like so:

    {
      "engines": {
        "node": "0.10.38"
      }
    }

Since versions of io.js and Node.js don't overlap. The "node" engine parameter can control both Node.js and io.js versions. You can also use a more specific "iojs" engine parameter if you'd like. For example, the following two statements both result in using io.js version v2.3.3.

    {
      "engines": {
        "node": "2.3.3"
      }
    }
    
    {
      "engines": {
        "iojs": "2.3.3"
      }
    }

If both parameters exist, Modulus will use the node version.

If the version is invalid, Modulus will default back to the most recent stable version of Node.js. Once deployed, your build output and application logs will show entries displaying the version of Node.js selected for use.

Modulus projects can also choose the version of npm used to install dependencies. By default the most recent stable version is installed on each deploy. To set the version of npm, simply define a "npm" engines parameter.

    {
      "engines": {
        "npm": "2.12.1"
      }
    }

If the version is invalid, Modulus will default back to the most recent stable version of npm.