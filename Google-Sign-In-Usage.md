### Sign In
To sign in with the Google account build a [GoogleAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/GoogleAuth.kt) object and call the `signIn()` method. Observe the auth result with any [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner) instance.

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