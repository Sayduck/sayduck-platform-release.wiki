Welcome to the Forest handling wiki!

### **Important note** before you continue reading: 
* Please always make sure you are working on or editing the correct product version. Most day-to-day actions need to be done using the "**Created**" product version
* Do not use the "Delete" option in any circumstances. 

# Product transfer to another customer

* Find the product you are looking for by typing in the search
* You should find and work only with the **"Created"** version (status column)

![image](https://user-images.githubusercontent.com/58690195/231130671-efbdda09-6dce-415f-8402-01171ea0eb28.png)

* Find **"Transfer"** button (3rd step in the screenshot below)
* Select the customer you need it to be transferred to

![image](https://user-images.githubusercontent.com/58690195/231133218-acef33e1-3fb1-4380-9c2d-81c9bb634f9e.png)

Note:
* Make sure all product versions that belong to this product moved correctly to the selected customer

Click on your product and the summary tab is loaded automatically, then go to **"Db all versions"**

![image](https://user-images.githubusercontent.com/58690195/231134871-ca7f5805-03d0-47cf-929b-7357d78fe7d6.png)

![image](https://user-images.githubusercontent.com/58690195/228896249-d82348b6-48e7-45d0-ac4d-055009efd7a2.png)

# **Adding Permissions for customers**
* Find "Customers" on your left hand side and find the customer by typing the name in the search

![image](https://user-images.githubusercontent.com/58690195/231136333-d0ac5731-a8ea-4cfe-ba90-aec068ccf489.png)
* All paying customers must have an active subscription (other accounts can be inactive already)

![image](https://user-images.githubusercontent.com/58690195/231153156-0dd3950d-1fd2-4220-8951-2da03cdcd7ac.png)
* Open the customer by clicking on its row (summary tab gets opened). Go to "Permissions.

![image](https://user-images.githubusercontent.com/58690195/231137646-022dcf7f-0dbf-4636-9a1a-64b608fab540.png)
* Check the existing permissions and search/add new ones by clicking on the **"Plus"** button

![image](https://user-images.githubusercontent.com/58690195/231143707-05a2f90e-89ec-4c5d-88de-91eea3956355.png)
* By clicking on the search bar, the drop-down appears or you can type it in.

# **Removing Permissions for customers**
* Prior steps are described in the permissions adding page
* Select the permission you want to remove. Then go to **"Actions"**.
**Attention:** select **"Dissociate the relationship"**

![image](https://user-images.githubusercontent.com/58690195/231150773-2ead586c-244e-4d10-8b54-ff4562feefdf.png)

# Duplicate a product
* Go to Products
* Search and find the product you are looking for
* Select your product
* Go to "**Actions**" and Press "**Duplicate**"
![image](https://user-images.githubusercontent.com/58690195/231168241-48c8763d-9148-47b6-b63f-b0ebd648609f.png)

# Add user to customer
* Go to Customers and search for the customer you need
* Select Users, then the "**Plus**" sign
![image](https://user-images.githubusercontent.com/58690195/231709857-2d37cdc9-fe92-4df0-a679-84dc1c5888e1.png)

# Export information as CSV
* Forest has a function "Export"
* Elements to export: UUID, product names, Preview/Editor links and other available information stored

* Go to Customers and select your customer
* Without selecting any products, hit "**Actions**" and select "**Export products**":
![image](https://user-images.githubusercontent.com/58690195/232041597-742f03e3-94a8-4766-8140-1ba05cbdf7bc.png)

* If you wish to export only a specific product (or few), you have to use filters. Once filtered out, go to actions and select export.

# Make products go OFFLINE
* Go to Customers and select the customer
* Hover on the status of the product which you want to put Offline, use your right-click to call the Edit menu
![image](https://user-images.githubusercontent.com/58690195/232047370-a5cb0f05-74db-4e58-b442-2ab8e80edf28.png)

* Select "**Offline**" and hit "**Save**"
![image](https://user-images.githubusercontent.com/58690195/232048736-e6901bdb-06af-4385-915d-abf146462114.png)

# Empty cache
**Functionality**
When a product is accessed on the viewer, the response from the API is cached (a copy is saved in memory) and will, from now on, be returned for the same query.

When we publish a product, we empty the cache for that product. This means that the next request from the viewer will get fresh data from our database.

There are some cases when we need to “adjust” a live product in the tech team and we want to see the change without republishing, therefore we need a way to empty the cache. This is why you can select a product and pick the action “empty cache”.

**Specific product**
![image](https://user-images.githubusercontent.com/58690195/231160664-fef504fb-791a-40cc-950f-96810371e662.png)

**All products (from the specific customer)**
Follow the screenshot steps:
* Go to Customers
* Select the customer
* Go to the list of the products that belong to this customer
* Select **"Action"**
* Select **"Clear All Products Cache"**
![image](https://user-images.githubusercontent.com/58690195/231161366-3ff78364-c243-4fd2-b6d8-28352de207ff.png)




