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
List with all the functions.

###     2.3 User Characteristics
This application is intended for anyone in possession of a mobile device. The usage of this application does not require any particular educational level. There is a need for a basic technical knowledge and familiarity with the online shopping process. 

There are two types of users involved in this application: customers and vendors.

Even though the same user account can perform both tasks, it can not happen simultaneously, therefore, the user will be either a customer or a vendor at any given time.

Customers will have access to the part of the interface in which browsing, adding to cart, comparing, checking out and tracking features are accessible.

Vendors, on the other hand, will have access to the posting and managing features.

Both user modes will have access to a profile editing function in which the main profile settings and information can be modified as desired.

###     2.4 Constraints
The main constraint for this application is internet access. Since the data is stored in a database, the system will be fetching the information from the database over the internet, it is then mandatory for the application to perform its main function to have access to the internet.

Another constraint will be the location of the users and products being purchased and sold. There could possibly be restrictions depending on the shipping carriers. 

The last constraint is the storage space of the device in which the application will be installed, although it is very unlikely for the current devices out in the market to not have sufficient memory space to accommodate this application’s data.  
###     2.5 Assumptions and Dependencies
Linked to the constraints, there are a few assumptions about the application.

Firstly, it could be assumed that it will always be used when connected to a fast, estable, and reliable internet source, however it could happen that the network being used is not estable making the application fetch data to slowly or not fetch it at all. 


# 3. Specific Requirements
## 3.1 External Interface Requirements

###     3.1.1 User Interfaces
The first screen a user will see is the login screen unless they have opted in to saving their login information. 

After the user has created or logged in to their account they will be brought to a new page with the option to choose between customer and vendor. The user will only have access to the vendor option if they are a verified vendor, otherwise they will be provided with information on how to become a vendor. This page will also have the option of skipping this page in the future if the user does not want to become a vendor.

If the user selects the customer option, they will be taken to a new page with access to products being sold on Sahara. The exact design of this page is to be decided however the following are some loose guidelines as to how the page should look:
The very top of the page will have a horizontal logo for Sahara, to the top left or top right hand side of the screen will be a trigram button (☰) for users to access the general menu.
Below the logo will be the search bar and cart button
Some future optional features may be included below the search bar.
Below optional features will be a random or selected assortment of products based on current trends or the users own search and purchase history. Recommended items will also be in this area.
The bottom will include helpful resources for users such as FAQ, contact, and other relevant information.

###     3.1.2 Hardware Interfaces
At a minimum, a user must have access to a smartphone with an internet connection. Specific hardware requirements, such as ram, processor, memory, are to be determined. It is unclear at this time whether or not a server will have an dependencies for a user outside of network capabilities and a minimum data bandwidth. Requirements for personal computers may be included at a later date, however current plans do not consider personal computers in their requirements.

###     3.1.3 Software Interfaces
The initial design is a cross platform mobile application for both IOS and Android, a user must have a smartphone running either operating system in order to access the application. OS version requirements are to be determined. Early plans include use of a cross platform SDK such as Flutter.io to develop this application for both IOS and Android. It is unclear at this time what dependencies using such an SDK will have for a user. Assumed minimum dependencies at this time are access to the IOS App Store or Google Play in order to download the application. The application will communicate with a server holding product and user information.

###     3.1.4 Communication Interfaces
Smartphones users use to access the application must be networked in order to communicate with the server to access required information for the application to run.   

## 3.2 System Features

###     3.2.1 System Feature 1: Create Profile

             3.2.1.1 Introduction
This feature allows users to create a unique profile that will handle their data within the application. This allows customers to compile lists of what they would like to purchase, allows potential vendors to verify themselves to sell through the app, and collects information for the user that is relevant to their interests.

             3.2.1.2 Stimulus/Response Sequence
The user will enter their desired login username, password, and email address. Upon submissions, this data will be sent to the server and stored in a hash table. This information will be held on the server, and readily accessible upon the user’s future logins.

             3.2.1.3 Associated Function Requirements
To allow this function, there must be a connection made between the user’s application and the server. Within the server, there must also be sufficient security (hashing/encryption) to protect user data, as well as sufficient storage to be able to hold the data of 1000+ users.

###     3.2.2 System Feature 2: Create Product for Sale

             3.2.2.1 Introduction
This function will allow a vendor to post an product that they want to sell. This can only be done through the “vendor” side of the app, and all products sold by a vendor are expected to be delivered within the specified time to maintain “verified” status.

             3.2.2.2 Stimulus/Response Sequence
The vendor will enter the title of the post, the description of the product, a minimum of one picture of the product being sold, the price per unit, the number of products of the same kind available for selling and up to ten descriptive tags. Upon submissions, this data will be sent to the server. The information will be held in the server and updated when major changes to the existence of the products occur (E.g. update the number of available products after one has been sold, update the price if changed by vendor.)

             3.2.2.3 Associated Function Requirements
To allow this function there are two previous requirements: being in the vending side of the application and being a verified vendor. 

###     3.2.3 System Feature 3: Purchase Product

             3.2.3.1 Introduction
This function allows the user to buy a product. This can be done by both vendors and customers. 

             3.2.3.2 Stimulus/Response Sequence
The user will look for a product using any of the available browsing methods. Once a product has been found it is required to set a quantity and select one from all the possible buying options (if any). Then the product has to be added to the cart. The next step is setting a billing and shipping information is there is no one by default. The user will then select a delivery option and review a summary page before the finalization of the purchase. 

             3.2.3.3 Associated Function Requirements
In order to purchase a product there are some requirements: having and being logged into an user account. Having a valid billing information as well as a shipping information. 

###     3.2.4 System Feature 4: Package Tracking

             3.2.4.1 Introduction
This feature will use the distributor’s API to track a customer’s package. It can be used by both customers and vendors.

             3.2.4.2 Stimulus/Response Sequence
The user will be able to choose a tab or button that will display their current deliveries. On the customer side, this would show active orders while on the vendor side, this will show products being sent. The status of these deliveries will be displayed upon selecting an product.

             3.2.4.3 Associated Function Requirements
This function will depend almost entirely on the API of the chosen delivery medium (e.g. UPS). The products that a user can see will be held on the server and accessible through the application. This data will be private to each user, and stored in a seperate database than the user’s login credentials and information.

###     3.2.5 System Feature 5: View Analytics

             3.2.5.1 Introduction
This feature will present the user with a variety of raw and interpreted data based on information from sales and customers.

             3.2.5.2 Stimulus/Response Sequence
The user will be able to adjust and select certain periods of time or other factors of data in order to better specify and identify the part of the market they are interested in.

             3.2.5.3 Associated Function Requirements
Data provided to users must be formatted and interpreted in useful forms and mediums. Depending on the type of data being presented or analyzed will determine such formats and interpretation. For example, types of products bought may be displayed in the form of a pie chart. Amounts of products bought may be shown in a bar or line graph. Furthermore, these formats and interpretation will be subject to user feedback in order to better inform vendors.

## 3.3 Performance Requirements
The performance requirements for the user side will be minimal since the application itself will be extremely light. Users will require <1gb of storage for the app itself and <512mb of memory. On initial testing and launch, the application will support the data for 10 users and will be quickly expanded to support 1000 after testing proves it capable of doing so. The application will store primarily text-based data, making it incredibly light on storage. This data will be a combination of user’s login data, transaction histories, and information about all transactions make through the app (e.g. purchase locations and preferences).

## 3.4 Design Constraints
This application will be light, and will therefore be limited primarily by the “screen real-estate”. This means that users will only be able to access one portion of the application at a time (e.g. shopping, selling, viewing data), limiting multitasking. However, this is a non-issue since these activities are mutually exclusive and there is minimal benefit to viewing multiple aspects at once. 

## 3.5 Software System Attributes
Availability - Sahara will be easily accessible to anybody with an internet connection for both the initial download and for general use. 
Security - Sahara will utilize server-side authentication for the protection of user accounts. The stored data will also be encrypted, meaning outside parties will still be unable to access user data in the event of a breach.
Scalability - Sahara is developed as a mobile application initially, with plans to bring it to general computers in a future patch.
Maintainability - Since Sahara is a lightweight application and simple in design, little work is required to keep it “up to date”. This is further bolstered by our use of the “agile” model, meaning the application is designed with changeability in mind.

