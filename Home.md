Welcome to the IAM wiki!

#Introduction 

IAM is a service that helps securely control access to your resource. A resource can be any information that can be accessed using any api. A user might have read access. He might not have write permission. Who has permission to what action on a resource is defined by a policy. This policy file is human readable and it is very easy to add or remove permissions for an user to any resource. 

 
#Resource

So there is this concept of a Resource. A resource needs to have a naming convention. The naming convention that we have adopted here is inspired from Amazon Resource Naming Format(ARN) which is used for AWS IAM. Here is a generic template:

**ssrn:product:service:region:account:resource**

- product identifies a product. This can be something like sm for SmarterMeasures and sp for SmarterProctoring.
- service identifies the service. For IAM resources, this is always iam.
region is the region the resource resides in. For IAM resources, this is always left blank.
- account is the account ID with no hyphens (for example, 123456789012).
- resource is the portion that identifies the specific resource by name.

Here is an example:

ssrn:ss:sm::578:user/8539699

Here we have an account identified by 578 and the resource is user/8539699. So the account 578 have many users under it. Here we are talking about the user who has an id 8539699. Ut can be understood here the resource has be to unique and meaningful. Here we are expecting that an account has one to many relationship with user model. If we wanted to refer to all users under the account 578 we can use an *.

ssrn:ss:sm::578:user/*
 
This resource is all users that this account 578 has. If there are 10 users associated with account this resource includes all of those 10 users.


# Action

Having identified a resource we want control their actions. So we need to have meaningful actions that can be performed on the resource. So we are expected to have a set of actions that can be performed on the resource. Let's say we have a delete action. Let's say we represent this action like this:


          sm:DeleteUser

This could be any string. Here sm: is augmenting the action to give it a context. 


# Policy Statement

Once we have our resource and action we write a policy following IAM structures. We have two choices. Allow or Deny. Here is an example of a Statement in a Policy. 


          {
         "Effect": "Deny",
         "Action": ["sm:DeleteUser"],
         "Resource": [
             "ssrn:ss:sm::578:user/8539699"
         ]

As can be understood a statement can have 3 main parts. Effect can have one of these 2 values: Allow or Deny.
So essentially this statement is denying action 'sm:DeleteUser' on the resource identified by 'ssrn:ss:sm::578:user/8539699'.

 
    
   