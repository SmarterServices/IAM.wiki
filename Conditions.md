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

```json
// the condition below will only allow the key to access sessions that were proctored by a specific proctor account.
"Condition": {
   "Equals" : {
     "session:proctorAccountSid" : "PAxx"
   }
}

// the condition below will only allow the key to access sessions that where scheduled using the register-blast scheduling module.
"Condition": {
   "Equals" : {
     "session:schedulingModule" : "register-blast"
   }
}
```