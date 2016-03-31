Modulus supports viewing the last 2000 lines of logs from a single servo of your project, which can be found on the Logs tab in the project dashboard. These logs do not automatically update on the page, but are a representation of your project's current live, real-time logs. Refreshing the page will retrieve them again. Remember, anything you write to the console in your application will be saved to these logs. Winston and Tracer are powerful logging modules if you'd like to amp up your logging library.

You can also view project logs using the command line interface.

    $ modulus project logs


# STREAMING

Streaming allows you to view your logs in real-time.

### WEB INTERFACE

By clicking the "Stream" button or "Start Streaming" link, you will be connected to a live stream of your project's log. The status of your stream connection can be found below the logs pane.



### CLI

You can use the "project logs tail" command to open a log stream for your project through the command line. See the CLI Reference for more information.

    $ modulus project logs tail -p "My Project"

# DOWNLOADING

If you require more log data or you would like to back-up these logs, you can use the download log function. This will download 50MB worth of log data (or all of the log data if < 50MB) for each servo in your project.

When you download your project logs, you'll receive a tarball for the project. Extract once to get the tar files for each of your servos. Further extraction of a servo tar file will give you a servo's individual project log file. The file names will include the servo ids. Combined with the SERVO_ID environment variable, you see which log came from which application instance.

### WEB INTERFACE

Clicking the "Download" button on the logs tab will open a prompt. Clicking "ok" will begin the download.



### CLI

Using the "-d" option, you can download your project logs in the Modulus CLI. See the CLI Reference for more information.

    $ modulus project logs -d

# CLEARING

Clearing your project logs will completely wipe the logs on all of a project's servos. This action cannot be undone, so use caution when executing this function.

### WEB INTERFACE

Clicking the "Clear" button on the logs page will open a prompt. Clicking 'Yes' will confirm the command and clear your logs.



### CLI

In the Modulus command line, you can use the "project logs clear" command to clear your project logs. See the CLI Reference for more information.

    $ modulus project logs clear
