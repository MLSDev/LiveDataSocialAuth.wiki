### Sign In
To log in with the Facebook account build a [FacebookAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/FacebookAuth.kt) object and call the `signIn()` method. Observe the auth result with any [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner) instance.

``` kotlin
FacebookAuth.Builder(this)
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
#### With the [FacebookAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/FacebookAuth.kt)
Call the `signOut()` method in the [FacebookAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/FacebookAuth.kt) object. The observable value is [Status](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/Status.kt)
``` kotlin
facebookAuth.logOut()
    .observe(this, Observer { status ->
        if (it.success) {
            // The user has been signed out
        } else {
            // Show the [status.message] if needed
            // Do your stuff on error 
        }
    })
```

#### With the [SocialAuthManager](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/SocialAuthManager.kt)
``` kotlin
SocialAuthManager.signOut(this).observe(this, Observer { status ->
    if (it.success) {
        // The user has been signed out
    } else {
        // Show the [status.message] if needed
        // Do your stuff on error 
    }
})
```