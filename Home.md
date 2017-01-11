 BloomyzBotique2 wiki!
 

 WEB APPLICATION SITE :

   This an web-application site which is built using spring and hibernate which makes it database independent.                            
   It is secured using Spring Security which satisfies all the modern security needs for a website.
   It has a role based access mechanism i.e Customer and Admin and also has a managemaent system for products.
 
   ADMIN - He will be able to add, delete, update any of the product.
 
   CUSTOMER -They will be able to browse all the products, perform cart operations ( add a product, remove or update the product) and buy as well.
 
PREREQUISITES :

  JDK 1.8
  Web Server supporting Servlets
  Apache Maven
  H2 database
  Modern web browser supporting HTML 5, CSS 3 and ECMAScript 6

3.Add the project to server and run the server.

4. After running server please run following query in h2 console to access admin account with username 'admin' and password 'admin'.
 ```sh
 insert into users (username,password,enabled,customerId) values
 ('admin','admin',true,'admin001');
  ``` 
  ```sh
 insert into user_authorities (username,authority) values ('admin','ROLE_ADMIN');
 
 ``` 
 
5. Enter the ip address of your machine ( 'localhost' if running locally) and port on which your web server runs.

 EXAMPLE:

 ```sh
  http://localhost:8080/ShoppingWebsite/
```
   NOTE- Configurations may differ for different Operating Systems.

  TECHNOLOGIES USED:
      Spring framework
      Hibernate ORM tool
      Angular JS
      Bootstrap 3
      HTML 5
      CSS 3

 CONTRIBUTORS:

     All roles were played alone 




 
 
 