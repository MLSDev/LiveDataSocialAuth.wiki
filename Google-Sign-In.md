### Sign In
To sign in with the Google account build a [GoogleAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/GoogleAuth.kt) object and call the `signIn()` method. Observe the auth result with any [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner) instance. The `signIn()` method returns the [LiveData](https://developer.android.com/reference/androidx/lifecycle/LiveData.html) object with the [AuthResult](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/AuthResult.kt) value type

``` kotlin
GoogleAuth.Builder(this)
    .requestEmail()
    .requestProfile()
    .enableSmartLock()
    .build()
    .signIn()
    .observe(this, Observer { authResult ->
        if (it.isSuccess) {
            // Do your further stuff with the [authResult.account] here
        } else {
            // Handle the [authResult.exception] here 
        }
    })
```
Call the `enableSmartLock()` if you want to use [Smart Lock for Passwords on Android](https://developers.google.com/identity/smartlock-passwords/android/)

### Sign Out
Call the `signOut()` method in the [GoogleAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/GoogleAuth.kt) object. The observable value is [Status](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/Status.kt)
``` kotlin
googleAuth.logOut()
    .observe(this, Observer { status ->
        if (it.success) {
            // The user has been signed out
        } else {
            // Show the [status.message] if needed
            // Do your stuff on error 
        }
    })
```

### Revoke access
To get access to the `revokeAccess()` method you need to cast the `googleAuth` to the [GoogleAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/GoogleAuth.kt) because of the `googleAuth` represents the abstraction layer class [SocialAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/SocialAuth.kt)
``` kotlin
(googleAuth as GoogleAuth).revokeAccess()
    .observe(this, Observer { status -> 
        if (status.success) {
            // Do your stuff on success
        } else {
            // Do your stuff on error
        }
    })
```
***
`this` represents the [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner)