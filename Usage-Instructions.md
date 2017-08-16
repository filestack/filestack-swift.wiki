*(Please make sure to follow the [Installation Instructions](Installation-Instructions) first.)*

### Integration into a Swift project

1. Import the framework into your code:
        
    ```swift
    import FilestackSDK
    ```
    
2. Instantiate a `Client` object by providing your API key and, optionally, a `Security` object:

    ```swift
    // Initialize a `Policy` with the expiry time and permissions you need.
    let oneDayInSeconds: TimeInterval = 60 * 60 * 24 // expires tomorrow
    let policy = Policy(// Set your expiry time (24 hours in our case)
                        expiry: Date(timeIntervalSinceNow: oneDayInSeconds),
                        // Set the permissions you want your policy to have
                        call: [.pick, .read, .remove, .stat, .store, .convert, .write])
    
    // Initialize a `Security` object by providing a `Policy` object and your app secret.
    // You can find and/or enable your app secret in the Developer Portal.
    guard let security = try? Security(policy: policy, appSecret: "YOUR-APP-SECRET") else {
        return
    }
    
    // Initialize your `Client` object by passing a valid API key, and security options.
    let client = Client(apiKey: "YOUR-API-KEY", security: security)
    ```

### Integration into an Objective-C project

1. Import the framework into your code:
    
    ```objective-c
    @import FilestackSDK;
    ```

2. Instantiate a `FSClient` object by providing your API key and, optionally, a `FSSecurity` object:

    ```objective-c
    // Initialize a `FSPolicy` object with the expiry time and permissions you need.
    NSTimeInterval oneDayInSeconds = 60 * 60 * 24; // expires tomorrow
    NSDate *expiryDate = [[NSDate alloc] initWithTimeIntervalSinceNow:oneDayInSeconds];
    
    NSArray<NSNumber *> *permissions = @[
      @(FSPolicyCallPick),
      @(FSPolicyCallRead),
      @(FSPolicyCallRemove),
      @(FSPolicyCallStat),
      @(FSPolicyCallStore),
      @(FSPolicyCallConvert),
      @(FSPolicyCallWrite)
    ];
    
    FSPolicy *policy = [[FSPolicy alloc] initWithExpiry:expiryDate
                                                   call:permissions];
    
    NSError *error;
    
    // Initialize a `Security` object by providing a `FSPolicy` object and your app secret.
    // You can find and/or enable your app secret in the Developer Portal.
    FSSecurity *security = [[FSSecurity alloc] initWithPolicy:policy
                                                    appSecret:@"7QUKQNWPB5H7PK4MEMMDVBN66E"
                                                        error:&error];
    
    if (error != nil) {
        NSLog(@"Error instantiating policy object: %@", error.localizedDescription);
        return;
    }
    
    // Initialize your `Client` object by passing a valid API key, and security options.
    FSClient *client = [[FSClient alloc] initWithApiKey:@"YOUR-API-KEY"
                                               security:security];    
    ```