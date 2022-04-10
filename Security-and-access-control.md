:arrow_right: Welcome to the phantom-be-codebandits wiki!
## Let us talk security.
## Introduction
In our application we deal with a multitude type of users from three main categories. Those categories are:
- Admins
- Drivers
- Operators
- Users (default)

To ensure security in our application, we are suing multiple techniques to ensure that the user is accessing only resources they are authorized to access. This WIKI serve a structure description of the roles and their respective permissions. In the end we will see how we designed our application with those roles in mind. 
> As a bonus. At the end we share a solution to get you started when you have to ship the product in question to their owner. **A server side script that will be used to create** a **`superuser`** in our application. In short its an admin account. Let get on with it.

## The resources
In our application we are dealing with a limited number of resources. Listed below
- Drivers
- Operators
- Routes
- Companies
- Buses

## Permissions for each role
Each predefined role has specific permissions to given resources as described above. Each role have specific permissions
### Driver - [Access and permissions]

            - Control the bus movement i.e. start, stop, and change bus speed.
            - View the bus movement
            - Edit their profile

### Operator - [Access and permissions]:
             - Manage (create, update, delete) routes
             - Manage (create, update, delete) buses
             - Manage (create, update, delete) bus to route assignment
             - Manage (create, update, delete) driver to bus assignment
             - View the bus movement
             - Edit their profile

### Administrator - [Access and permissions]:
Admin have access to all resource and he will be responsible to the creation of other high level users like admins and operators.


             - Register and remove both drivers & operators
             - Manage (create, update, delete) routes
             - Manage (create, update, delete) buses
             - Manage (create, update, delete) bus to route assignment
             - Manage (create, update, delete) driver to bus assignment
             - View the bus movement

## Access management
For access management we used a combination of a great npm package **`access-control`** :white_check_mark: `Don't re-invent the wheel`. [Check it here](https://www.npmjs.com/package/accesscontrol). Mind that the package deals with `CRUD` as in **create, read, update, and delete** which is what we needed. With a combination of defined grants and attributes. We built two custom middle-wares:
- CheckpermissionAny : That is used for bulk update and delete as well as bulk read
- Checkpermissioown: User when a user is accessing individual profile. 
> Did we need both two :interrobang: Probably not, but the need may arise and we want be able to handle future changes. You can customize to your needs.

### How middlewares work (Refer to our own)
All we had to do is to check for the type of request and call the specified method on the access_grants.
```js
"POST" // we use 
const permission = accessControl.can(req.user.role).createAny(<resource>)
// attach attributes to the request
if (yes) req.attributes = permission.attributes

```
### How we use attributes
With attributes defined, all we have to do is call `filterData` method on the `accessControl` object before returning the response
```js
const data = accessControl.filterData(data, req.attributes)
return data // filtered data
```

## Bonus
As promised, we have a script to create a superuser. The feat was proving to be a challenge. But as a team we have a really interactive and funny way of creating a super user. The code is self explanatory. [Refer to this file linked here](https://github.com/atlp-rwanda/phantom-be-codebandits/blob/ft-register-drivers-and-operators-cp-10/src/utils/superuser.js) and ensure to add a script in the package.json that reference the file to be executed.
```js
"scripts":{
"createsuperuser":"node <path-to-file>"
}

npm run createsuperuser //follow the instructions
```
Example: Refer to the pictures below on how the script works


> This file can also be executed in Heroku as a command. Which prove how robust this can be improved. The script is completed with all required validation for `password, email, name` and can be customized. 

## Conclusion
On the security side we still have so many improvements to do. In the meantime. Let me express my gratitude as the team scrum master when we were working on this feat. You can follow them and explore their amazing project on their profiles.
### Team members:
- :white_check_mark: Ivad Yves Habimana [[Github profile](https://github.com/Yvad60), [Twitter](https://twitter.com/)]
- :white_check_mark: Samuel Shyaka Dushimimana [[Github profile](https://github.com/samuel-shyaka-dus)]
- :white_check_mark: Adeodatus Abdul Niyokwiringirwa [[Github profile](https://github.com/Abdulkeza)]
- :white_check_mark: Fabrice Hafashimana [[Github profile](https://github.com/feyton)]

### Honorable mentions:
- Musinda Kadhuwa [[Github profile](https://github.com/Jkadhuwa)]
- Dieudone Mukunzi [[Github profile](https://github.com/mukunzidd)]

<h2>:computer: :computer: Happy Coding :computer: :computer:</h2>

## Gallery
#### Create super user script
![image](https://user-images.githubusercontent.com/28519395/162618100-317d3727-6603-4b79-a404-22f6a826ba7e.png)
![image](https://user-images.githubusercontent.com/28519395/162618103-148a904f-a51f-48b0-b343-66fe34bc10c5.png)
![image](https://user-images.githubusercontent.com/28519395/162618107-c2a09a82-1ce2-4bda-b2ce-8e616197c78c.png)
![image](https://user-images.githubusercontent.com/28519395/162618108-ca22e097-9622-4b45-afc7-e12d71147dfa.png)

