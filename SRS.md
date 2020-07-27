[SRS.pdf](https://github.com/Naeem1721/CSE327.6_Summer2020/blob/master/SRS.pdf)
1.Introduction
Nowadays many of the people of the world are suffering from Covid-19. Since independence Bangladesh achieved
much progress in the basic needs domain, but this virus can extract major services from the basic needs system.
So, for this reason, we have to make a new system where anyone can find his/her needs during this pandemic
situation.
1.1 Purpose
In this pandemic situation, WHO declared us for staying at home. But, for continuing our regular life, people
have to get out of the house to complete their basics needs. So that our vision is that people need not go out
from home for completing their basic needs. People can complete their basic needs like Food, Treatment, and
Accommodation in one platform.
1.2 Intended Audience
This Software Requirements document is intended for:
• Developers
• Project tester
• End users
1.3 Intended Use
Developers: Developers are responsible for the design and maintenance of software programs for any operating systems or applications, such as word processing or database management systems. Developers create
software programs customized for a specific organization, or software that is suitable for a wide variety of
consumers or business users.
Testers: Testing is a critical part of the development process.Test programs to ensure that they meet the
requirements of the specification and that they are free of errors, known as bugs. Developers test the programs
by entering data and trying out all program functions. They may also ask users to try test versions of programs
to ensure that they are easy to use.
Users: At last users, can use this application and give their valuable feedback to us. 
1.4 Product Scope
This project is being taken so that the people can get good service from this site with lower expenditure.
The main purpose of our project is to satisfy our users and reduce Covid-19 infection. In this project, we
concerned about the plan and design of our site. In this project, there will be many functions, choices, and
offers for users.
•Here People can search for their needs easily and very fast staying at their home.
•Also farmers can sell their product staying their house.
•The product quality will be maintained very strictly.
•For online payment users' security will be maintained.
•For delivery man he can take his remuneration at any time from the admin office. ‘

2.Overall Description
This project has some specific goals such as decreasing the suffering of common people and give them proper
marketing service. Here users can get all their basic needs services from our project. Users can search product, buy
products which are their basic needs in this pandemic situation
2.1 User Classes and Characteristics
There are four types of users in our system. They are :
• Buyer
• Seller
• Admin
• Developer
Buyer: Buyer has the full right to take any kind of decision. According to his decision admin and
The developer can update the system.
Seller: Also the seller has the full right to take any kind of decisions like the buyer. According to his decision, admin
and developer can update the system
Admin: Admin has full access to the system which means admin is able to manage any activity with
regard to the system. The admin can change any information stored in the database system. He can add,
delete, edit, update any information. He is the highest privileged user who can access to the system.
Developer: Developer has the right to change/update any feature. He can also change the user interface and
can introduce a new design for the system.
In our system, we have some goad and also we have some wanted users. They are :
• Farmer
• Businessman
• Job holder
• Unemployed people
Farmer: Farmers can sell their products staying their home by registering our site. They can capture the
picture of his goods and upload it to our site with its price.If the admin can accept their goods with its asking
price then the farmer can get a confirmation message and our worker will go to a farmers house, take his goods
by giving him money.
Businessman: Businessmen who have small or large companies like garments, shoe companies, Pharmacy shops, etc. They can capture the picture of their goods and upload it to our site with its price. If the admin can accept
his goods with its asking price then the farmer can get a confirmation message and our worker will go to
a farmers' house, take his goods by giving him money. Also, businessmen are our targeted buyers so also they can
buy their product from this site.
Job holder: Govt and privet job holders are our targeted customers or user.
Unemployed people: They can register our site by giving their contact and other information.
2.2 User Needs
Farmer: Farmer means producer here farmer can sell his goods by our site. He will have to give his product
information on our site and if its quality is OK then we give him a conform message. After buying we will renew its price and upload it to our site. At last, buyers will buy it on our site and we will provide it in buyers' houses.
Businessman: Any Businessman who have the necessary goods, they can sell us by this site.If their product is
OK, then we will buy it and upload it to our site. At last, people can buy this product staying in their house. Also,
this businessman can buy their other need from this site
Conscious people: people who are conscious of this pandemic situation they can buy their products
from this site staying their home.
Capitalists: People who live in the capital they more necessity about this site because pandemic is worse in
the capital. So people can not go outside to buy their needs.
Unemployed people: People who have no jobs can get a delivery job from this site. many people lost
their job in this pandemic .so they can register this site and get a delivery job.
2.3 Operating Environment
our project will be a website so we can run it in any operating system. We will make our database using Mysql.
So if anyone can want to test it he will run it using Mysql localhost. When we complete it fully then we will
host it and anyone can access it using an internet connection. We wish it work perfectly and it reduces our crisis
during this pandemic.
2.3 Operating Environment
our project will be a website so we can run it in any operating system. We will make our database using Mysql.
So if anyone can want to test it he will run it using Mysql localhost. When we complete it fully then we will
host it and anyone can access it using an internet connection. We wish it work perfectly and it reduce our crisis
during this pandemic.
2.4 Constraints
Technical Constraints:
•User must have a cell phone which has a good internet connection.
•Users age will be at least 18.
•User have to Capture a photo of their product very clearly.
•User should understand some basic English meaning.
Business Constraints:
•We buy the product from our users and sell it on our site including the transportation cost, So for this reason
the Price will become high sometimes.
•Sometimes we can not produce products quickly because of resource limitation.
•Sometimes we have to produce product quantity limitation because of product scarcity.
2.5 Assumptions
•We assume that the user has a good internet connection.
•We assumes that users can read English and understand its Bengali meaning.
•We assume users have the habit of using any online ordering site.
6
Chapter 3
Requirements
There are two types of requirements on our site. The requirements are:
• Functional requirements
• Non-functional requirements
3.1 Functional Requirements
3.1.1 System Feature
User Features
•Search Option. Anyone can search his needs from our site just putting the name of the needs in the search
bar.
•Select category. Here user can select his wanted category product.
•See product information. When users select their product then they will see the product information by
clicking the product.
•Add to cart option. When the user chooses their product then they will add it in their cart. But for doing this
at first he has to register our site.
•checkout option. Here user can edit his product quantity, can delete any product from the cart, can see the
product details with the total price.
•Payment option. Here users get two types of payment options offline and the online users can choose one. Online
payment will be through BCash or PayPal. and offline is cash on delivery.
•Order confirmation. Here the user gets a confirmation message about his product.
•Sell product. Here users like a farmer can sell their product by this site. He just has to send his product sell
request to the admin.
•Delivery man conformation. Here a delivery man will get any product request and confirm the admin that
he will take it and reach the home front of the user.
Admin Features
•See all products. Admin can see all the product which is available on our site. He also sees the product which
wants to sell a farmer or another businessman on him.
•Edit product. Admin can add any new product on our site also he can delete any unnecessary product from
this site.
•Edit user. Admin can add new users and delete any user from our site.
Special Feature
•Corona virus affection possibility testing. Here user can test their Corona Virus affected possibility of
giving their health information on our site. Our site gives him an approximate result by analyzing his data.
Chapter 3: Requirements 
3.1.2 External Interface Requirements
• Use Interface
Front-end :HTML , CSS, JavaScript.
Back-end: PHP, MySQL.
• Hardware Interface
Windows 10,8,7, A browser like google chrome which supports CSS, HTML JavaScript.
3.2 Non Functional Requirements
There are many other types of Non-Functional Requirements, all of which can have a critical impact on the
performance, scalability, and usability of our site.
• Security: It is important to specify the level of security. Our site automatically log out all users after a
certain period of inactivity. The user’s web browser will never display their password.
• Privacy: Our system will have Data back up option so that damage or crush data can be recovered by
using data backup.
• Speed of web services: Website loading speed is an important thing. Our site will load very fast if the
internet connection will good.
• Accessibility: Our site will ensure the basic accessibility standards form.
• Searching speed: In our site users will search their needs very fast.
• Quality :
•Correctness: Our product quality will be 100 percent quality full and admin will ensure this.
•Usability: Our sits Usability will very high because It will satisfy the maximum number of uses need.
•Maintainability: The admin panel will maintain the server for better services. They always try
to update it.
•Availability: Our site will available to store the user request and give them different services according
to their request.