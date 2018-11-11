# Sahara: Software Requirements Specification

## 1. Introduction
###     1.1 Purpose
The purpose of this document is to give a detailed description of Sahara. It will explain the main features and functionality of the software, how users will interface with it, and the expectations for what the software will do. This document is intended for users of the software, including both the customers and vendors.

###     1.2 Scope
Sahara will be an application through which the user will be able to create an account, search for products and visualize recommendations to purchase, and be able to list their own products for sale. The app will primarily focus on the back end which involves data collection for recommendations and compiling metrics such as region-specific sales. Since sales vendors and companies will have access to this data and be able to post their own products, the app will offer a much more streamlined vendor-customer relationship. Vendors will more readily understand their demographics and be able to set up easier online sales, and customers will have more efficient access to company’s products. 

###     1.3 Terminology
-SRS: Software requirements specifications.
-Sahara: The name of the application being developed.
-Screen real-estate: The amount of space certain pieces of information occupy on the screen
-Client: Person/s or company that were initially interested in the application development and ultimately make the main non-technical decisions in the application’s functionality. 
-User: Someone that interacts with the application.
-Customer: A user that exclusively makes use of the browsing and buying features.
-Vendor: A user that makes use of the posting and selling features.
-Cart: Collection of all the products that have been selected by a customer and are waiting for the checkout completion or removal.
-2FA: Two Factor Authentication, a secondary method of verifying an account owner through email or other mobile app along with their password.
-Product: An product available for sale to customers through the client or vendors.
-Tag: A descriptive word for a product. In this app, used for categorization, description and recommended product display purposes. Products may have several tags.
-Analytics: Data and displays of information gathered from users who have purchased products. Automatically interpreted for the vendors and client to view.
-API: Application Programming Interface. Allows multiple applications to communicate with each other.
-SDK: Software Developer Kit. Set of tools for applications creation.

###     1.4 References
K. V. (2017, February). Software Requirements Specification for Gephi [PDF]. Aristotle University of Thessaloniki.

IEEE Computer Society. (1998, October 20). IEEE Recommended Practice for Software Requirements Specifications. Retrieved September 25, 2018, from https://cc.csusm.edu/pluginfile.php/1332091/mod_resource/content/1/IEEE Spec.pdf

###     1.5 Overview
This SRS is divided in three chapters. The first one briefly describes the application and it’s main purpose. The next chapter contains more details about the expected product functions, and an overview of the key features of Sahara. The third and last chapter the constraints and functionality of the product, however, this chapter is written mainly for developers as it is a more technical section that describes the functionality of the software.


## 2. Overall Description
###     2.1 Product Perspective
Sahara is being developed for anyone looking to buy or sell using an online medium. The key difference between this apps and others on the market is the integration and ease of access of data for people looking to sell, and the versatility for customers and vendors alike. This app will provide vendors with analytics derived from their sales, allowing them to more readily expand their areas of influence and ensuring that no business opportunities are missed. Vendors can also utilize their app to create an online presence, allowing them to sell and list goods to customers with ease through the mobile client.

This product is closed source, but is developed in a way to be readily changed based on user feedback. Currently, this app is developed to run in a mobile environment, and will be expanded to feature a desktop client for Windows systems in the future.

###     2.2 Product Functions
    User (Customer): One of two possible uses of the application. Customers are users who browse products provided by vendors. They are the default user type and may become vendors if they follow the verification process. They have access to all default customer settings listed below.
	    Sign Up: users can create an account by entering the required data.
    Login: users have the option to login into a previously created account.
Profile: overview and managing of all major profile options, listed below.
	    Orders: the user can access to multiple information here:
	    Previous Orders: see information regarding the user’s purchases that have been placed, payed and delivered previously.
	    Tracking Orders: see information regarding the user’s current purchases. One the order has been confirmed and the delivery label has been created and provided by the carrier. 
	    Cancelled and Returned Orders: access information regarding cancelled and returned purchases.
	    Change Password: Allows the user to change their password as necessary. They will also have the option of implementing 2FA for more account security.
    Billing Information: Allows the customer to set a default billing information for convenience. Allows the customer to hold up to four different billing information slots if they choose to change.
    Shipping Information: Allows the customer to set a default shipping information for convenience. Allows the customer to hold up to four different shipping information slots if they choose to change.
    Vendor Settings: This setting is only available to verified vendors. Explained further below. This will be grayed out with information regarding vendor verification.
    Privacy: the privacy setting allows the user to monitor how the data collected on them is used and whether they can receive any external communication from the app. Notifications about purchases will always be enabled. The user may opt out of having their data included in the analytics provided to the client and vendors. They can select which types of notifications they would like to receive, such as vendor messages, newsletters, deals, and reviews.
     Reviews: customers will be able to view all reviews they have made previously as well as edit them as needed.
     Delete Account: the customer will have the option of deleting their account after authenticating themselves using their password (or 2FA). If the customer is also a vendor, they will need to follow additional protocol listed in the vendor section below.

     Search: A general search bar for users to search for product they would like to purchase.
     Predictive search: search will attempt to predict what product the customer is searching for based on products available for sale.
     Search History: allows the user to browse their previous searches chronologically.

    Cart: allows the user to have a quick general look of the products that are currently in the cart.
	Checkout: last step before the order is placed. The user has to select some options before formalizing the order. These options are: billing method, shipping address, shipping method, discount code, intended use of product, order overview and confirmation.
		
    Product: overview of a selected product.
	    View product information: gives a more detailed view of a the product and its specifications.
	    Recommended products: Other products will be recommended to prospective customers based on products other customers have purchased with the product being viewed, customer location, and tag matches.
	    Reviews: Every product on the store will have the option to be reviewed by customers who have purchased the product. An average of all reviews for a product will be displayed at the top of the product’s page. All individual reviews will be available to prospective customers below the product information and recommended products.

    User (Vendor): Vendors are the second user type. They must follow the verification process in order to be able to sell products on the application.
    Profile: A vendor will have access to all other settings listed above for customers. More vendor settings will be available to customers who have fulfilled the requirements necessary to become a verified vendor.
	    Product Settings: All products sold by a vendor will have a piece of information or setting, unique to the vendor, attached to each product. Vendors will be able to change this information and settings here.
	    Payment Settings: Vendors will be able to update their settings for payments from sales. This is a separate option from billing information for customers as it deals with payments from sales rather than paying for a product.
	    Order Settings: Vendors will be able to update common settings regarding orders such as discount options or gift settings.
	    Shipping Settings: Vendors will be able to update the information provided to customers regarding shipping status, such as estimated dates.
    Sell: Vendors will have the option to create a new product for sale.
	    View products on sale: allows the vendor to quickly see a list of all the products they are selling with a summary of the most important information regarding them, price, days on market, stock quantity, sold quantity. They will also be able to edit, hide, show, or remove their existing products.
	    Sell new product: this will allow the vendor to create a new product they would like to sell. This process needs some required fields to be filled: title, description, price, available shipping methods, tags, quantity.		
    Analytics: allows the vendors to inspect the details of their sales in depth. This will show a variety of useful data for vendors and the client, such as: age range of average customers, customer gender, purpose of purchase (gift, personal use, educational use, professional use), regions shipped to, search history, recommended, user & vendor profiles, user personal info, sale analytics for app owner and vendors. Customers may opt out of having this information provided to vendors.
    Customer Support: Vendors will be able to access all customer support requests for their products.

 