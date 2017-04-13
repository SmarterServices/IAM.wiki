# Introduction 

IAM is a format (syntax) that helps securely control access to your applications at the resource level. A resource can be any information that can be accessed using any api. A user might have read access. He might not have write permission. Who has permission to what action on a resource is defined by a policy. This policy file is human readable and it is very easy to add or remove permissions for an user to any resource. 

This library was largely inspirded by the [AWS IAM](http://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) service.  Unlike AWS, this library does not actually provide any "server" component, rather it simply defines the standard format that can be integrated into another authentication service.  For example, SmarterServices has an a dedicated service that handles all things authentication including authenticating users, maintaining state, etc.  This service utilizes the IAM format and libraries.
 
# Resource

So there is this concept of a Resource. A resource needs to have a naming convention. The naming convention that we have adopted here is inspired from Amazon Resource Naming Format(ARN) which is used for AWS IAM.  We have prefixed ours as ```ssrn``` (SmarterServices Resource Name).  The format of the Resource Naming Format should be as follows:

``` text
ssrn:partition:service:region:account:resource
```

- ```partition``` The partition that the resource resides in.  For us this is always ```ss```.   
- ```product``` identifies a product. 
- ```service``` identifies the service. For example, in the context of SmarterServices this is ```sm``` for SmarterMeasure and ```sp``` for SmarterProctoring.
- ```region``` the region that should be restricted to.  This can be left blank to allow access across any region.
- ```account``` is the account ID with no hyphens (for example, 123456789012).
- ```resource``` is the portion that identifies the specific resource by name.  In general this carries a syntax of ```resource-type/id```.  However this can be extended upon to have as many ```/``` segments as you wish.

Here is an example:

``` text
ssrn:ss:sm::578:user/8539699
```

Here we have an account identified by 578 and the resource is user/8539699. So the account 578 will have many users under it. Here we are talking about the user who has an id 8539699. It can be understood here the resource has be to unique and meaningful. Here we are expecting that an account has one to many relationship with user model. If we wanted to refer to all users under the account 578 we can use an *.

``` text
ssrn:ss:sm::578:user/*

```

This resource is all users that this account 578 has. If there are 10 users associated with account this resource includes all of those 10 users.

# Action

Having identified a resource we want control actions on we can now either allow or denie actions. The most intuitive way to manage this is to create meaningful action names for each action that can be performed on the resource.  For example, if we have an action that is for deleteing users it might be represented as:

``` text
sm:DeleteUser
```

This could be any string. Here sm: is augmenting the action to give it a context. 

## WildCards

Actions also support wildcard format.  For example if you want to grant access to all actions within an application you specify the action as:


``` text
sm:*
```

For even more flexiblity, you can specify the wildcard within the action name as such:

``` text
// Assign to all actions that start with sm:Delete
sm:Delete*

// Assign to all actions that are end with Users
sm:*Users
```

# Policy Statement

Once we have our resource and action we write a policy following IAM structures. We have two choices. Allow or Deny. Here is an example of a Statement in a Policy. 

``` javascript
{
	"Effect": "Deny",
	"Action": ["sm:DeleteUser"],
	"Resource": ["ssrn:ss:sm::578:user/8539699"]
}
```
As can be understood a statement can have 3 main parts. Effect can have one of these 2 values: Allow or Deny.
So essentially this statement is denying action 'sm:DeleteUser' on the resource identified by 'ssrn:ss:sm::578:user/8539699'.

Likewise if you wanted indicate that the user should not have access to delete anything within an account you can specify the policy as:

``` javascript
{
	"Effect": "Deny",
	"Action": ["sm:Delete*"],
	"Resource": ["ssrn:ss:sm::578:*"]
}
```

> Notice in both statements above we are omitting the region with by specifying ```::```.  This means the user will not be allowed to preform this action regardless of the server that the request is made to.

# Policy Evaluation Logic

When a request is made, the IAM service decides whether a given request should be allowed or denied. The evaluation logic follows these rules:

* By default, all requests are denied.
* An explicit allow overrides this default.
* An explicit deny overrides any allows.

The order in which the policies are evaluated has no effect on the outcome of the evaluation. All policies are evaluated, and the result is always that the request is either allowed or denied.

 
    
   