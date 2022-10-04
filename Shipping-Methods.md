While the Community Store package includes some flexible shipping calculation methods by default, further methods can be extended via additional add-ons. 

A shipping method can look at all aspects of an order to determine one or more shipping options/prices, with there being effectively no limit as to how complex it needs to be.

The example shipping method provided at https://github.com/concretecms-community-store/community_store_shipping_example
can be used as a reference for the naming and structure required in a shipping method add-on. You can take this example method, rename the classes and folders (replacing 'example' with whatever you need) and then expand on it as necessary.

Each method has at least three files:
- The standard package controller.php file (for installing the package and shipping method)
- A dashboard form element, which provides the fields for configuring the method
- A Shipping Method Type class, including functions to determine if a method is currently eligible and another to return a list of calculated 'offers'

You can add as many additional fields to the Shipping Method Type as necessary, to store shipping configuration data. This is a Doctrine entity, meaning you can define fields using 'annotations'. 

Beyond these requirements there is nothing stopping you from installing additional dashboard pages, using additional database tables and or connecting to external APIs to determine shipping options. The method simply needs to return an array of ShippingMethodOffer objects via the getOffers function.