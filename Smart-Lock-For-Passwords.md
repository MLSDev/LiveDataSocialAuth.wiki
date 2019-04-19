Build the [SmartLock](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/smartlock/SmartLock.kt) object
``` kotlin
val smartLock = SmartLock.Builder(WeakReference(this))
    .disableAutoSignIn()
    .setAccountTypes(IdentityProviders.GOOGLE, IdentityProviders.FACEBOOK)
    .build()
```
#### Request credential and auto-sign in
The `requestCredentialAndAutoSignIn()` method returns the [LiveData](https://developer.android.com/reference/androidx/lifecycle/LiveData.html) object with the [AuthResult](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/AuthResult.kt) value type
``` kotlin
smartLock.requestCredentialAndAutoSignIn()
    .observe(this, Observer { authResult -> 
        if (it.isSuccess) {
            // Do your stuff with the [authResult.account]
        } else {
            // Handle an error from the [authResult.exceptin]
        }
    })
```

#### Save credential
Save the user's [Credential](https://developers.google.com/android/reference/com/google/android/gms/auth/api/credentials/Credential) by calling the `saveCredentials()` method
``` kotlin
smartLock.saveCredentials(credential)
    .observe(this, Observer { status ->
        // Do your stuff
    })
```

#### Request credential
The `requestCredential()` returns the [LiveData](https://developer.android.com/reference/androidx/lifecycle/LiveData.html) object with the [CredentialRequestResult](https://developers.google.com/android/reference/com/google/android/gms/auth/api/credentials/CredentialRequestResult) value type

``` kotlin
smartLock.requestCredential()
    .observe(this, Observer { credentialRequestResult ->
        if (credentialRequestResult.status.isSuccess) {
            // Do your stuff with the [credentialRequestResult.credential]
        } else {
            // Resolve the request result according to the [credentialRequestResult.status]
        }
    })
```

#### Delete credential
Delete the user's [Credential](https://developers.google.com/android/reference/com/google/android/gms/auth/api/credentials/Credential) by calling the `deleteCredentials()` method
``` kotlin
smartLock.deleteCredentials(credential)
    .observe(this, Observer { status ->
        // Do your stuff
    })
```
***
`this` represents the [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner)