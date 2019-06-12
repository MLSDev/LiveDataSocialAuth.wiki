### With the [FacebookAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/FacebookAuth.kt)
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
### With the [SocialAuthManager](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/SocialAuthManager.kt)
``` kotlin
socialAuthManager.signOut(this).observe(this, Observer { status ->
    if (it.success) {
        // The user has been signed out
    } else {
        // Show the [status.message] if needed
        // Do your stuff on error 
    }
})
```
***
`this` represents the [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner)