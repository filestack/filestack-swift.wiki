Both regular and Intelligent Ingestion uploads use the same API function available in the `Client` class. However, if your account has Intelligent Ingestion support enabled and you prefer using the regular uploading mechanism, you could disable it by setting the `useIntelligentIngestionIfAvailable` argument to `false` (see the relevant examples below.)

### Swift Example

```swift
// Initialize a `Policy` with the expiry time and permissions you need.
let oneDayInSeconds: TimeInterval = 60 * 60 * 24 // expires tomorrow
let policy = Policy(// Set your expiry time (24 hours in our case)
                    expiry: Date(timeIntervalSinceNow: oneDayInSeconds),
                    // Set the permissions you want your policy to have
                    call: [.pick, .read, .store])

// Initialize a `Security` object by providing a `Policy` object and your app secret.
// You can find and/or enable your app secret in the Developer Portal.
guard let security = try? Security(policy: policy, appSecret: "YOUR-APP-SECRET") else {
    return
}

// Get an URL pointing to the local file you would like to upload.
guard let localURL = Bundle.main.url(forResource: "YOUR-IMAGE", withExtension: "jpg") else { 
    return
}

// Initialize your `Client` object by passing a valid API key, and security options.
let client = Client(apiKey: "YOUR-API-KEY", security: security)

let uploadProgress: (Progress) -> Void = { progress in
    // Here you may update the UI to reflect the upload progress.
    print("Progress: \(progress)")
}

// Call the function in your `Client` instance that takes care of file uploading.
// Please notice that some of the parameters are optional and have default values.
let multiPartUpload = client.multiPartUpload(// Set the URL pointing to the local file you want to upload.
                                             from: localURL, 
                                            // Set the destination storage location here.
                                            // Please notice that Amazon S3 is currently the only 
                                            // supported storage location so you can omit this parameter,
                                            // and Amazon S3 will be assumed.
                                            storage: .s3, 
                                            // Set to `false` if you don't want to use 
                                            // Intelligent Ingestion regardless of whether it is available 
                                            // for you.
                                            useIntelligentIngestionIfAvailable: true, 
                                            // Set the dispatch queue where you want your upload progress 
                                            // and completion handlers to be called. 
                                            // Remember that any UI updates should be performed on the                       
                                            // main queue.
                                            // You can omit this parameter, and the main queue will be
                                            // used by default.
                                            queue: .main,
                                            // Set your upload progress handler here (optional)
                                           uploadProgress: uploadProgress) { response in
    // Try to obtain Filestack handle
    if let json = response?.json, let handle = json["handle"] as? String {
        // Use Filestack handle
    } else if let error = response?.error {
        // Handle error
    }
}

// Cancelling ongoing multipart upload.
multipartUpload.cancel()
```

### Objective-C Example

```objective-c
// Initialize a `FSPolicy` object with the expiry time and permissions you need.
NSTimeInterval oneDayInSeconds = 60 * 60 * 24; // expires tomorrow
NSDate *expiryDate = [[NSDate alloc] initWithTimeIntervalSinceNow:oneDayInSeconds];
FSPolicyCall permissions = FSPolicyCallPick | FSPolicyCallRead | FSPolicyCallStore;

FSPolicy *policy = [[FSPolicy alloc] initWithExpiry:expiryDate
                                               call:permissions];

NSError *error;

// Initialize a `Security` object by providing a `FSPolicy` object and your app secret.
// You can find and/or enable your app secret in the Developer Portal.
FSSecurity *security = [[FSSecurity alloc] initWithPolicy:policy
                                                appSecret:@"YOUR-APP-SECRET"
                                                    error:&error];

if (error != nil) {
    NSLog(@"Error instantiating policy object: %@", error.localizedDescription);
    return;
}

// Get an URL pointing to the local file you would like to upload.
NSURL *localURL = [[NSBundle mainBundle] URLForResource:@"YOUR-IMAGE" 
                                          withExtension:@"jpg"];

// Initialize your `FSClient` object by passing a valid API key, and security options.
FSClient *client = [[FSClient alloc] initWithApiKey:@"YOUR-API-KEY"
                                           security:security];


void (^uploadProgress)(NSProgress *) = ^(NSProgress *progress) {
    // Here you may update the UI to reflect the upload progress.
    NSLog(@"Progress: %@", progress);
};

// Call the function in your `FSClient` instance that takes care of file uploading.
// Please notice that some of the parameters are optional and have default values.
MultipartUpload *multipartUpload = [client multiPartUploadFrom:localURL
                                                       storage:FSStorageLocationS3
                            useIntelligentIngestionIfAvailable:YES
                                                         queue:dispatch_get_main_queue()
                                                uploadProgress:uploadProgress
             completionHandler:^(FSNetworkJSONResponse * _Nullable response) {
            
                 NSDictionary *jsonResponse = response.json;
                 NSString *handle = jsonResponse[@"handle"];
                 NSError *error = response.error;
            
                 if (handle) {
                     // Use Filestack handle
                     NSLog(@"Handle is: %@", handle);
                 } else if (error) {
                     // Handle error
                     NSLog(@"Error is: %@", error);
                 }
             }
];

// Cancelling ongoing multipart upload.
[multipartUpload cancel];
```