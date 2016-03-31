Auto Scaling allows you to define rules based on resource usage that Modulus will use to automatically scale your project.

# HOW DOES AUTO SCALING WORK?

Auto scaling automatically scales up or down your project to a number servos in a region based on your preset rules. Each project lives in a region (By default, your project is hosted in the “joyent us-east-1” region). You can set the minimum and maximum amount of servos per region, and set region based rules to scale within your servo limits. Rules can be set based on CPU usage, memory usage, and/or response time.

If you have notifications setup for “scaling,” you will receive a notification when your project auto scales. For more information on setting up notifications, please visit notification documentation.

# SETTING UP AUTO SCALING

    NAVIGATE TO YOUR PROJECT DASHBOARD


    CLICK ON THE "AUTO-SCALING" TAB


    CLICK "ADD A REGION"


# SELECT A REGION AND SET YOUR SERVO LIMITS

For each region, set the maximum and minimum servos you want to use.

##### Note: Projects only scale up 1 servo at a time. After each increment, Auto Scaling will wait until enough data is generated to scale up or down again.

Note: You must be running at least one servo in a region for auto scaling rules to be run. For more information on setting your servo regions, please visit the Scaling documentation.


    CLICK "ADD A RULE"


# SET UP YOUR SCALING RULES

Rules are based on these factors:

+ CPU Usage
+ Memory Usage
+ Response time

​
Repeat this step if you need to add more rules.

Once you have finished entering all of your regions and rules, you are ready to go.

##### Note: If you have conflicting rules, Auto Scaling will scale up to ensure that your project has enough capacity.