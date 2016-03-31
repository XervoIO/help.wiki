Custom domain support is provided at no extra change for all Modulus projects. Because Modulus provides multi-region and multi-provider deployments, setting up proper custom domains and DNS can be a challenge. This guide will provide instructions for simple single-region deployments all the way up to complex multi-region environments.

# BRIEF DNS OVERVIEW

DNS is the system that resolves friendly domain names to IP addresses. Modulus custom domains work by configuring your DNS service to resolve your domain name to the IP address of a Modulus balancer. Modulus itself does not provide DNS services. Typically your domain registrar, like GoDaddy and Namecheap, also provide DNS services that are easy to use for simple applications. For complex environments, there are specific DNS services like Route53 and Dyn that provide sophisticated routing options.

# LOAD BALANCING OVERVIEW

Before we get into detailed instructions, it's important to know how load balancing at Modulus works. Modulus is comprised of many load balancers that accept traffic and route the request to one of your project servos. From the highest level, all that's required is that when someone requests your domain, it resolves to the IP address of a Modulus balancer.

Projects hosted on Modulus do not receive dedicated IP addresses. Each Modulus balancer has a static IP address and handles incoming traffic for many different projects and routes the traffic to the correct servo. Modulus uses the incoming host header to know what project to route traffic to. The host header contains the domain that was requested. For the most part, you never have to worry about setting this header. All browsers and http clients will supply the host header automatically. Because Modulus requires the host header, only http(s) traffic is supported.

# MODULUS LOAD BALANCERS

Modulus has many balancers in different regions and providers. The rest of this guide will explain which balancers should be used for your specific application.
 

 

|Amazon Web Services|      Joyent      |Digital Ocean      |
|:-----------------:|:----------------:|:-----------------:|
| **US East**       |**US East**       | **US East**       |
| 54.236.216.66     |72.2.116.221      |104.236.66.147     |
| 52.4.134.139      |72.2.116.217      |104.236.69.131     |
|  **EU Amsterdam** |**EU Amsterdam**  |**EU Amsterdam**   |
|    n/a            |37.153.100.41     | n/a               |
|    n/a            |37.153.100.39     | n/a               |
|**Asia Singapore** |**Asia Singapore**|**Asia Singapore** |
| n/a               | n/a              |128.199.68.65      |
| n/a               | n/a              |128.199.68.64      |



Modulus also provides URLs that are health-checked DNS entries that contain all of the above IP addresses. These will typically be used for CNAMEs and described in more detail in the rest of the document.

| Region                       | Load Balancer URLs                     |
|:----------------------------:|:--------------------------------------:|
|     AWS US East              |    aws-us-east-1a.onmodulus.net        |
|     Joyent US East           |   joyent-us-east-1.onmodulus.net       |
|   Joyent EU Amsterdam        |  joyent-eu-ams-1.onmodulus.net         |
|  Digital Ocean US East       |  digitalocean-us-nyc-3.onmodulus.net   |
| Digital Ocean Asia Singapore |  digitalocean-asia-sgp-1.onmodulus.net |








 

# YOUR ONMODULUS.NET URL

Every project gets assigned an onmodulus.net URL that can immediately be used to request the project. All onmodulus.net domains are configured as health-checked geo-dns. This means balancers will be removed automatically if they fail a health check and what balancer the domain resolves to depends on where your user is geographically. This provides a general solution that will work for all projects, but might not be optimal because your users might resolve to a balancer in a region/provider where you haven't scaled any servos into. Our balancers automatically take care re-routing the request to the correct region, but this adds an additional network hop.

To find your onmodulus.net URL, you can simply goto your Administration tab in your project dashboard. It will be listed directly under the "Custom Domains" header.



# MOD.BZ DOMAINS

Modulus provides the ability for you to assign a custom mod.bz short domain to any project. This gives you the ability to create a more user friendly domain to share without having to go through the whole process of registering and configuring your own custom domain. The DNS setup behind all mod.bz domains works identically to onmodulus.net, which means it's a general solution that will work for all projects, but may not be the most optimal solution. Using a mod.bz domain is very simple. You can simply specify any mod.bz domain following the instructions in Step 1 of this guide and it will immediately be available. If the domain is already taken by another user, you'll have to choose another.

 

### STEP 1. SETTING CUSTOM DOMAINS ON PROJECT

The first thing that has to be done is to tell Modulus what domains a project should respond to. This is done on the project dashboard administration tab.

 



 

The above example shows the setup for the Modulus blog. We've configured blog.mod.bz and blog.modulus.io. To use blog.mod.bz there is no additional setup required. Since we control the DNS settings for blog.modulus.io, we now have to properly configured the domain to resolve to a Modulus load balancer. These instructions are outlined in the rest of this document.

 

It's important to remember that these domains are very explicit. www.example.com is a different domain that just example.com. For most simple applications, it works best to use the wildcard support and simply set the domain to *.example.com.

# WILDCARD DOMAIN SUPPORT

Modulus supports wildcard subdomains.



 

In the above example I've configured *.example.com for my project. This means our balancers will route all subdomains of example.com to this project. For instance api.example.com, www.example.com, test.example.com, and all other subdomains will go route here.

 

If wildcards are used, Modulus will first look for an exact match before routing to the wildcard. This allows you to send specific subdomains, for instance api.example.com, to one project while all other subdomains go to a different project.

    Project A

    Project B





In the above example, api.example.com will be routed to Project A while all other subdomains will be routed to Project B.

### STEP 2. GET YOUR BALANCER ENDPOINTS

What balancers you choose to use depends on what regions and infrastructure providers you're scaled into. You can see this information by clicking the "Change Scale Options" link on your project dashboard:



This will display a page showing how many servos in each region you're currently scaled into:



In the above example I have scaled 2 servos into Amazon us-east-1a. The balancer IPs and region URLs that apply to this region are all defined at the top of this article.

### STEP 3. POINT YOUR DOMAIN TO MODULUS

This is the most complicated step because there are many domain registrars and DNS services and they all work a little different. However, no matter what DNS service you're using, the underlying concepts and terms are the same.

# CNAME

The easiest option is to use a CNAME against an existing domain that already points to Modulus. A CNAME is basically a pointer to another DNS entry. This means you can CNAME to your onmodulus.net URL, your custom mod.bz short domain, or a Modulus region URL. Typically you'll want to have your domain resolve to the balancer in the same region you have application instances, so the most common setup will be to CNAME to a region URL (e.g. aws-us-east-1a.onmodulus.net).

CNAMEs do have an important limitation. In many cases you won't be able to CNAME your root domain, and if the DNS services allows it, like Namecheap, they recommend against it. CNAMES will work for all subdomains, for instance www.example.com (www is the subdomain).

So for example, if my project is only scaled to AWS us-east-1a, I'd want to configure my CNAME to point to the aws-us-east-1a.onmodulus.net region URL. All region URLs are defined at the top of this article.



The above screenshot is from Namecheap and shows a typical CNAME configuration. It has the root domain (@) redirecting to www. Namecheap recommends against using CNAMEs to resolve the root domain. The www subdomain is then a CNAME to the Modulus AWS US East region URL.

# A RECORDS FOR ROOT DOMAINS

In most cases, the easiest approach to get root domain support is to use an A record. A records explicitly define which IP addresses your domain should resolve to. Basic A records are a very simple solution but you do lose some functionality that Modulus provides when using a CNAME. All of the Modulus region URLs are health-checked, which means balancers that aren't reachable are automatically taken out of rotation and your users will seamlessly start resolving to other IP addresses. When using A records, the records are all explicitly defined by you, so it's up to you to make changes in the event that balancers are experiencing issues. In most cases status.modulus.io will report failed balancers and indicate the recommended IP addresses to switch to.

Typically you'll want to define an A record for every Modulus balancer IP in the region you're application is scaled into. DNS, by design, will automatically round-robin balance your users to all defined IP addresses.

So for example, if my application is scaled into AWS us-east-1a, I'd configure three A records for each of the IP addresses in the table at the top of this article.



The above screenshot shows how to configure my domain to support all three AWS us-east-1a balancers. I've configured records for both the @ (none, or root domain) and *, which means all subdomains.

# MULTI-REGION CUSTOM DOMAINS

If your Modulus application is scaled into multiple regions or infrastructure providers, DNS begins to get complicated. In order to properly facilitate this setup, a managed DNS service like Route53 or Dyn is required.

A system known as geo-DNS is required to send users who are geographically located in each region to the closest Modulus balancer. In the following example, let's assume we have an application scaled into Digital Ocean us-nyc-3 and Digital Ocean asia-sgp-1. With this setup, we want users closest to us-nyc-3 (New York) to go to those balancers and users closest to asia-sgp-1 (Singapore) to go to those balancers. Which balancers are in which regions are documented at the top of this article.

We're going to use Route53 as our example Managed DNS service. In order to use a managed DNS service, you'll have to properly configure your domain name's nameservers. Please refer to the documentation specific to your registrar and Route53 to set this up.
After you've created a Hosted Zone in Route53, you'll then need to create a record set for each geographic region. A Hosted Zone basically refers to a domain name. A record set is a specific DNS entry for the domain.



The above screenshot is the default configuration when I add modulus.io as a Hosted Zone. Let's now configure blog.modulus.io with a geo-dns system. I now need to add a Record Set to add an entry.



This entry will control where users from North America will go. I added both Digital Ocean us-nyc-3 balancers as A records, set the Routing Policy as Geolocation, and set the Location to North America. The ID you set is just a friendly string for you to easily identify it. Once this is all filled in, click Save.

Now I need to create a 2nd record set for the Singapore region. You simply follow the same steps again but replace the balancer IPs with Singapore:



The last thing we need to do is create a record set for the "Default" region. This will apply for users outside of North America or Asia. For the most part, datacenters in us-east are a good general option, so I'll configure the default region as the same balancers as the us-nyc-3 region:

 



There are many more regions available and you can get very granular in your geo-dns, but what I've configured is a good starting option. Now what I've got is three record sets for blog.modulus.io. Users in North America will resolve to the Digital Ocean us-nyc-3 balancers, users in Asia will resolve to the Digital Ocean asia-sgp-1 balancers, and users everywhere else will just default to the us-nyc-3 balancers.

 



I now have a multi-region deployment with geo-dns configured, which will provide a truly global application and fast response times for users all over the world.

# HEALTH CHECKED DNS

To get the highest availability possible, you'd want to add health checks to your DNS. Route53 is a good option for this as well. You may have noticed when you were setting up geo-dns entries that there was an "Associate with Health Check" option. This allows you to link a DNS record with a health check. If the health check fails, that DNS entry will not be provided and users will automatically fail over to other balancers.

The first step is to create health checks for every Modulus balancer you'll be using. In the above examples, I have four separate balancers, so I'll require four health checks.



Setting up a health check is pretty straightforward. You'll first give it a descriptive name and then the IP address and protocol. The IP address is simply the balancer's IP address from the table at the top of this article. TCP is a good protocol because it's a fast and easy way to determine if the balancer is available for connections.

 

It'll take a minute or two to update, but eventually the balancer will show its health in the list:



You'll have to repeat this process for all balancers IPs that apply to your specific environment.

 

In order to use health-checked DNS you'll have to make a small change to how each record set is configured. In the previous example we have a record set for each region with multiple balancers in each. Unfortunately this won't allow us to take individual balancers out of rotation. If the health check fails, both balancers in the record set will be removed. This means we have to create an individual record set for each balancer and region.



Above is an entry for one Digital Ocean us-nyc-3 balancer. You can see I've reduced the A records to a single endpoint and selected to associate it with the matching health check. I also reduced the TTL to 60 seconds. You don't want a long TTL because users won't re-resolve the domain until that expires. I now have to create record sets for all other regions. Since I have 6 total balancers (2 in default region, 2 in North America, and 2 in Asia), I would require 6 record set entries. If you did configure the record sets from the previous geo-dns example, those can be removed once the new record sets are created. 

When this is all complete, I now have a multi-region, health checked, system that provides global routing and automatic failover of unreachable load balancers. This is a recommended environment for any large-scale production application that requires a high degree of uptime.