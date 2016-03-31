The Modulus add-on marketplace allows you to add functionality from your favorite service providers, instantly and directly to your applications.

# QUICK START

Head over to the add-on marketplace to find the right add-on for your project, choose the plan that fits your needs,  and click "Add" to provision the add-on. Once provisioned, all you need to do is restart your project, which recompiles the environment. Once your restart is finished you are ready to start using your new add-on.

In most cases you only need to a Node module to utilize an add-on. In some cases you will need some bootstrapping code which is usually available in the add-on's documentation. Always consult the add-on's documentation before you dive in and start using it.

# PROVISIONING AN ADD-ON

Add-ons can be provisioned from either the add-on marketplace or using the Modulus command line interface.

Provisioning an add-on creates environment variables inside your project, which contain access information to the add-on provider's service. The add-on environment variables are visible on the Administration tab of your project dashboard, or from the Add-Ons tab in your project dashboard.

You can also see add-on environment variables from the command line interface.

# USING AN ADD-ON

Always start by consulting the documentation of the add-on for details on using a specific add-on.

Each add-on includes documentation on how to use the service as a Modulus add-on. In most cases, you will need to require the provider's Node module before using the service. For example, the mongo add-on creates an environment variable named MONGO_URL that contains the connection string for your database. Typically you provide this connection string to a MongoDB driver or ORM in your application, IE you must use a Node module.

# BILLING

Charges associated with add-ons are invoiced on the 1st of every month, and account for the previous month's usage. Users are charged for their invoices on the 4th of every month.

# PRICING TIERS

The Modulus add-on marketplace is comprised of a tiered billing system. Tiers are defined as a fixed monthly cost, with a fixed allocation of resources determined by the provider. The provider also determines the pricing for each tier, and Modulus does not exercise any control over these prices or resource allocation of their services.

Your choice of tiers can be changed at any time during the month.

# PRO-RATED BILLING

All billing is pro-rated based on the amount of time you have selected a tier, with charges being accrued hourly. If a user changes tiers in the middle of a month, the billing will reflect the two partial months on the two different tiers.
