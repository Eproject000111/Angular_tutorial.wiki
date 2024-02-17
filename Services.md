# 1. What is Angular Services?

* It is a class to provide a service to other component, directive and services.the Service may be fetching data from the back end, running a 
  business logic, etc
* Service is a piece of reusable code with a focused purpose. A code that you will use in many components across your application
* Our components need to access the data. You can write data access code in each component, but that is very inefficient and breaks the rule of single responsibility. The Component must focus on presenting data to the user. The task of getting data from the back-end server must be delegated to some other class. We call such a class a Service class. Because it provides the service of providing data to every component that needs it.

# 2. What angular Services are used for?

* Features that are independent of components such a logging services
* Share logic or data across components
* Encapsulate external interactions like data access

# 3. Advantage of angular Services

* Services are easier to test.
* They are easier to Debug.
* We can reuse the service at many places.

# 4. How to create a service a service in angular?

* An Angular service is simply a Javascript function. 
* All we need to do is to create a class and add methods & properties. We can then create an instance of this class in our component and call its methods.
* One of the best uses of services is to get the data from the data source. Let us create a simple service, which gets the product data and passes it to our component.

### Product Model
Create a new file under the folder src/app and call it product.ts

export class Product { 
 
    constructor(productID:number,    name: string ,   price:number) {
        this.productID=productID;
        this.name=name;
        this.price=price;
    }
 
    productID:number ;
    name: string ;
    price:number;
}

The Product class above is our domain model.

### Product Angular Service
* Next, let us build an Angular Service, which returns the list of products.
* Create a new file under the folder src/app and call it product.service.ts

product.service.ts
import {Product} from './product'

export class ProductService{
 
    public  getProducts() {
 
        let products:Product[];
 
        products=[
            new Product(1,'Memory Card',500),
            new Product(1,'Pen Drive',750),
            new Product(1,'Power Bank',100)
        ]
 
        return products;
    }
}

* First, we import the Product model from the product.ts

* Next, create ProductService class and export it. We need to export so that the Components & Other service class import it and use it

* The getProducts method returns the collection of the products. In this example, we have hardcoded the products. In real life, you would send an [HTTP GET](https://www.tektutorialshub.com/angular/angular-http-get-example-using-httpclient/) request to your back end API to get the data

* Now our service is ready.

* Note that the above class is a simple JavaScript function. There is nothing Angular about it.

### Invoking the ProductService

* The Next step is to invoke the ProductService from the component. Open the app.componet.ts and add the following code.

import { Component } from '@angular/core';
 
import { ProductService } from './product.service';
import { Product } from './product';
 
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
})
 
export class AppComponent
{
 
   products:Product[];
   productService;
 
   constructor(){
     this.productService=new ProductService();
   }
 
   getProducts() {
     
     this.products=this.productService.getProducts();
   }
  
}

* We start with importing Product & ProductService
* We create an instance of ProductSerivce in the constructor of the AppComponet. In real-life Angular Apps, we use the [Dependency Injection in Angular](https://www.tektutorialshub.com/angular/angular-dependency-injection/) to inject the ProductSerivce in the constructor.

* The getProducts method calls the getProducts method of the ProductService. It returns a list of Products, which we store in the local variable products

### Injecting Services into Component
* In the example, we instantiated the productService in the Component directly as shown below

this.productService=new ProductService()

* Directly instantiating the service, as shown above, has many disadvantageous

1. The ProductService is tightly coupled to the Component. If we change the ProductService class definition, then we need to update every code where service is used
1. If we want to change ProductService with BetterProductService, then we need to search wherever the ProductService is used and manually change it
1. Makes Testing difficult. We may need to provide mockProductService for testing and use the ProductService for Production.

* We can solve this by using the [Angular Dependency injection](https://www.tektutorialshub.com/angular/angular-dependency-injection/)




***
