We are going to create an iOS project that integrates SecureCommunications library and communicates with a backend that uses [SecureCommunicationsVapor](https://github.com/supakonoha/SecureCommunicationsVapor). Please, visit its [Wiki](https://github.com/supakonoha/SecureCommunicationsVapor/wiki/How-to) to implement the backend example in Vapor.

# Getting Started

Open Xcode and create a new Project -> iOS -> App. Put the name you want, selecting `SwiftUI` on `Interface`, `SwiftUI App` on `Life Cycle` and `Swift` on `Language` and create it.

# Add SecureCommunications

On `File` menu, select `Swift Packages` and `Add Package Dependency`. Introduce the URL of the library repository `https://github.com/supakonoha/SecureCommunications` and select `Up to Next Major` version `1.0.0` and add it to your app target.

# Implement the call to `hello` endpoint

We are going to create a new Swift class into the project `ContentViewModel` that will manage the communication with the server:

```swift
```


# Note

Remember, you cannot use Simulator with this app because Secure Enclave works only on real devices.
