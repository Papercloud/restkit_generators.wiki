The validator generator generates a category on `ModelName`, adding validation (currently, only presence validation is auto-generated) based on the validations on your Ruby models.

```
rails g rest_kit:validator ModelName --ios-path=../path/to/ios/project/dir
```

## RKGValidator
The first time that you run the validation generator, an additional class, `RKGValidator`, will also be generated. This class currently acts a wrapper for a validation library of your choosing to validate your models with, by letting you implement some simple methods:

`- (void)addPresenceValidatorForField:(NSString *)field`: A call to this method is generated for every field you validate the presence of per model, and the basic implementation for this method would be that given a model key-path, an instance of your own validator will add presence validation to it.

```
- (void)addPresenceValidatorForField:(NSString *)field
{
    // Use your choice of validator to add presence validators.
     [self.validator addValidationForAttribute:field];
}
```

`- (BOOL)hasErrors`: When you call `[myModelInstance validate]`, `hasErrors` will be called on the created `RKGValidator` instance, and the expectation is that your implementation of `hasErrors` will set the `invalidKeyPaths` attribute to the array of key-paths that failed validation, the method will also return true / false depending on the presence of errors or not.

```
- (BOOL)hasErrors
{
    // Implement your validation here.
     self.invalidKeyPaths = [self.validator validate];

     if (self.invalidKeyPaths.count > 0) {
         return true;
     }

    return false;
}
```
