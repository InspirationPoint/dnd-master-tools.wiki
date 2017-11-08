This page is for design mockup pictures with developers comments about functional elements and expected user experience.

> _Example from different project (**drigexe**, we should delete it later):_

_ This section provides a general description of **web pages**, that we plan to use in our project, and **navigation** between them._

 _There were defined **three types of users** in the system during the  process of decomposition: company user, provider user and customer. _

 _Also we made a decision to add **administrator** to perform managment of the system . _

 _Each type of user will have a list of available actions and, therefore, a list of available web pages._
 
 _For navigation ease, hereinafter descriptions of this pages will be separated on  **four following sections**:_


  _Pages available for:_

 _- [administrators](#admin_pages)_
 _- [company users](#company_pages)_
 _- [provider users](#provider_pages)_
 _- [customers](#user_pages)_


_It should be mentioned, that there is a type of pages available for **all types of users**:_

_- [authorization / registration page](#auth)_


_### <a name="admin_pages"></a>Pages available for administrators:_

_- [product catalog management page](#product_catalog_management)_
_- [sales managment page](#sales_management)_
_- [bonuses management page](#bonus_management)_
_- [payment schemes management page](#payment_scheme_management)_
_- [feedbacks management page](#feedback_management)_
_- [users administration page](#user_managment)_


_### <a name="company_pages"></a>Pages available for company users:_
_- [company profile](#company_profile)_
_- [orders management page](#order_list)_
_- [catalog of modules](#module_list)_
_- [catalog of products](#product_catalog)_
_- [request registration page](#request_page_company)_
_- [list of providers](#supplier_info)_


_### <a name="provider_pages"></a>Pages available for provider users:_
_- [provider profile](#provider_profile)_
_- [requests management page](#request_page)_
_- [reports management page](#reports)_
_- [list of provided modules](#modules)_

_### <a name="user_pages"></a>Pages available for customers:_
_- [personal profile](#user_profile)_
_- [list of orders](#orders_user)_
_- [catalog of products](#product_catalog)_
_- [products info pages](#product_info)_
_- [shipping cart](#bucket)_


_### <a name="auth"></a>Authorization / registration page_

_On this page there are two options to enter: to sign in and to sign up._
_If guest chooses the first option, than it is required to input login and password. After that user will see personal profile._

_In the second case you need to fill  the registration form with the requested information (name, login, password, etc.)._
_It should be mentioned that this type of signing up registrates only customers. Administrator adds other types of users in the system by himself._

_After that user will see his personal profile too._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/sign%20in.JPG)_
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/sign%20up.JPG)_

_### <a name="company_profile"></a>Company profile_

_Company profile includes personal information of user, including some log messages, and the set of _
_elements that refer to the company's services: page of orders management, list of provider, catalog of modules, catalog of products._
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/company%20user%20profile.JPG)_

_### <a name="order_list"></a>Orders management page_

_This page shows a list of incoming orders and gives an opportunity to expand each order to watch order info._

_It also provides abilities to check presence of modules required to fill an order and:_
_- show status "no modules" and give user the ability to make a request if modules_
_- set date, when the order will be ready, and change order status to "in progress" if modules are present_
 _right now. This action also causes sending  of request  to the provider at the same time._
_- when the order is ready, change status on "Done"._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/order%20management.JPG)_
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/order%20info.JPG)_


_### <a name="module_list"></a>Catalog of modules_

_It displays a list of modules with their images and the number of items in storage._

_In case of the absence of items in storage,  it displays "Not available" notion and it _
_is possible  to order items by entering a numder and clicking on the appropriate button._

_After that, inscriprtion displays the approximate date of delivery near the module description._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/modules%20company.JPG)_

_### <a name="product_catalog"></a>Catalog of products_

_Is a list of products with images. Each product item has a button "Add to cart"._

_Each element is clickable. Click action causes  product info page opening._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/products%20company.JPG)_
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/catalog1.JPG)_
_### <a name="request_page_company"></a>Request registration page_

_It allows you to add modules, enter number of item to each of them , choose a provider and submit a reply._

_In the case if you came on this page from catalog of modules, module will be already chosen by default. It will be required only to enter the number of items and to specify a provider._

_In the case if you came on this page from order management page, you need to choose only a provider._
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/request%20form.JPG)_

_### <a name="supplier_info"></a>List of providers_

_Page displays a  list of providers. Each of them contains name and a list of provided modules._

_It is possible to make a reply to any provider by clicking the appropriate button near provider's descritpion._
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/providers.JPG)_
_### <a name="provider_profile"></a>Provider's Profile_

_Provider's profile includes personal information  and the set of elements that refer to  services available to them: a list of provided modules, _
_replies management page and reports management page._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/provider%20profile.JPG)_
_### <a name="request_page"></a>Requests management page_

_Shows a  list of requests. Each of them can be executed by entering the date of arrival, the cost of delivery and clicking on the appropriate button._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/requests%20management.JPG)_

_### <a name="reports"></a>Reports management page_

_On this page provider user can watch reports about all delivered shipments. To form the report provider should enter period about which he wants to know something._
_He will see info about all delivered shipments and a sum of profit provider gained._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/reports%20management.JPG)_

_### <a name="modules"></a>List of provided modules_

_Represents a list of modules. Provider user can customize it by adding and deleting items. _
_When you add module, you should input its cost and choose a type._

_You can also delete items._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/provided%20modules.JPG)_

_### <a name="user_profile"></a>Personal profile_

_It includes personal information and a set of elements that refer to the services available for a customer: a list of orders, product catalog and a shopping cart._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/Customer%20profile.JPG)_

_### <a name="orders_user"></a>List of orders_

_Shows a list of registered orders with the status of their execution._

_You expand each element to watch info about each of them._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/order%20management.JPG)_


_### <a name="product_info"></a> Product Information_

_Contains product info, the list of modules, the price, discount and a list of feedbacks._

_It is possible to add your feedback._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/product%20info.JPG)_

_### <a name="bucket"></a>Shopping cart_
_Shows a  list of chosen products, their number and total price. It is possible to remove an item and register your order._
_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/shopping%20cart.JPG)_
_### <a name="product_catalog_management"></a>Product catalog management page_

_Displays a list of products with information about them._

_The administrator has the right to add, edit or remove items from the database._

_When he clicks on "Add" button, pop up shows up with fields in which is possible to enter info about the product._

_In the case of a clicking "Delete" button pop up asks you to confirm the operation._


_### <a name="sales_management"></a>Sales managment page_

_Displays a list of sales with the information about each of them (time until it ends, the list of products, the amount of discount)._

_It is possible to add a new sale, edit or remove one of the existing ones._

_### <a name="bonus_management"></a>Bonuses management page_

_Displays a listo f bonuses with information about each of then (sum of products bought by customer, the size of the discount)._

_It is possible to add a new bonus, edit or remove one of the existing ones._


_### <a name="payment_scheme_management"></a>Payment schemes management page_

_Displays a list of of schemes for calculating the information for payment contract (time, cycle, percent)._

_It is possible to add a new scheme, edit or delete one of the existing ones._

_### <a name="feedback_management"></a>Feedback managment page_

_The page displays a list of all the feedbacks left in the system, ordered by time._

_The administrator has the ability to remove any of them._

_### <a name="user_managment"></a>Users management page_

_The page displays a list of all users in the system._

_Administrator can change the role to any user from the list._

_![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/management%20page%20template.JPG)_

_## Use case diagram_
_![](https://github.com/vviital/SCJ_Images/blob/master/Use%20Case.png)_