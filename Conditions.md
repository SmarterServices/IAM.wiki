## Operators

| Condition Operator  | Description  |
|---|---|
| Equals  | Exact matching, case sensitive  |
| NotEquals  | Negated matching  |
| Like  | Case-sensitive matching. The values can include a multi-character match wildcard (*) or a single-character match wildcard (?) anywhere in the string. |
| NotLike  | Negated case-sensitive matching. The values can include a multi-character match wildcard (*) or a single-character match wildcard (?) anywhere in the string.  |
| GreaterThan  | "Greater than" matching  |
| GreaterThanEquals  | "Greater than or equals" matching  |
| LessThan  | "Less than" matching  |
| LessThanEquals  | "Less than or equals" matching |

## Name Spaces
The keys can have the following name spaces which will all then carry their own values that can be limited by.

### session

| Value  | Description  |
|---|---|
| proctorAccountLocationSid  | The sid of the location that was assigned to the proctoring sessions.  |
| proctorAccountSid  | The sid of the proctor account that was assigned to the proctoring sessions.  |
| enrollmentSid  | The sid of the enrollment that the key should be limited to. |
| examConfigurationSid  | The sid of the exam configuration the key should be limited to.  |
| examSid  | The sid of the exam that the key should be limited to.  |
| courseSid  | The sid of the course that the key should be limited to.  |
| userSid  | The sid of the user that the key should be limited to. |
| schedulingModule  | The scheduling module value that the key should be limited to. If the user attempts to make a request to a session that does not have this module, it will be denied. |

The condition below will only allow the key to access sessions that were proctored by a specific proctor account.
```json
"Condition": {
   "Equals" : {
     "session:proctorAccountSid" : "PAxx"
   }
}
```
The condition below will only allow the key to access sessions that where scheduled using the register-blast scheduling module.
```json
"Condition": {
   "Equals" : {
     "session:schedulingModule" : "register-blast"
   }
}
```

## Multiple Value Conditions
**_This is currently not supported but this is how we want it to work. The information below mirrors what AWS does, we would like to implement very similar to this._**

A Condition element can contain multiple conditions, and each condition can contain multiple key-value pairs. The following figure illustrates this. Unless otherwise specified, all keys can have multiple values.

![](http://docs.aws.amazon.com/IAM/latest/UserGuide/images/AccessPolicyLanguage_Condition_Block.diagram.png)

Let's say you want to let John use a resource only if a numeric value foo equals either A or B, and another numeric value bar equals C. You would create a condition block that looks like the following figure.

![](http://docs.aws.amazon.com/IAM/latest/UserGuide/images/AccessPolicyLanguage_Condition_Example1.diagram.png)

Let's say you also want to restrict John's access to after January 1, 2009. You would add another condition, DateGreaterThan, with a date equal to January 1, 2009. The condition block would then look like the following figure.

![](http://docs.aws.amazon.com/IAM/latest/UserGuide/images/AccessPolicyLanguage_Condition_Example2.diagram.png)

If there are multiple condition operators, or if there are multiple keys attached to a single condition operator, the conditions are evaluated using a logical AND. If a single condition operator includes multiple values for one key, that condition operator is evaluated using a logical OR. All condition operators must be met for an allow or an explicit deny decision. If any one condition operator isn't met, the result is a deny.

![](http://docs.aws.amazon.com/IAM/latest/UserGuide/images/AccessPolicyLanguage_Condition_Block_AND.diagram.png)



