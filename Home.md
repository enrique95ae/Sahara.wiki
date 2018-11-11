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


 