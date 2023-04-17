# Empty cache

## Functionality
When a product is accessed on the viewer, the response from the API is cached (a copy is saved in memory) and will, from now on, be returned for the same query.

When we publish a product, we empty the cache for that product. This means that the next request from the viewer will get fresh data from our database.

There are some cases when we need to “adjust” a live product in the tech team and we want to see the change without republishing, therefore we need a way to empty the cache. This is why you can select a product and pick the action “empty cache”.

## Specific product

![image](https://user-images.githubusercontent.com/58690195/231160664-fef504fb-791a-40cc-950f-96810371e662.png)

## All products (from the specific customer)

Follow the screenshot steps:

* Go to Customers
* Select the customer
* Go to the list of the products that belong to this customer
* Select **"Action"**
* Select **"Clear All Products Cache"**

![image](https://user-images.githubusercontent.com/58690195/231161366-3ff78364-c243-4fd2-b6d8-28352de207ff.png)